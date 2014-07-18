**[Overview](#overview)**
* [What PipelineDB is desgined for](#designed for)
* [What PipelineDB is **not** designed for](#not designed)

**[Event ingestion pipeline](#ingestion)**
* [Proxying](#proxying)
* [Decoders](#decoders)
* [Encodings](#encodings)
* [Stream buffer](#stream buffer)

**[Query flow](#query flow)**
* [StreamScan](#streamscan)
* [Merge requests](#merge requests)

**[Continuous views](#continuous views)**
* [Type inference](#type inference)
* [Materialization](#materialization)
* [Push](#push)

<a name="overview"/>
### Overview

PipelineDB was conceived out of a dissatisfaction with the technology currently available to build and operate streaming data pipelines. As an example, a common architecture used for streaming pipelines is [[Kafka|http://kafka.apache.org/]] **(ingestion)** feeding into [[Storm|https://storm.incubator.apache.org/]] **(computation)**, which in turn writes the results of its continuous computations out to a persistent store such as [[HBase|http://hbase.apache.org/]] or [[Cassandra|http://cassandra.apache.org/]] **(storage)**. These types of setups involve deploying and operating multiple complex data processing systems, usually across a relatively large amount of hardware. Additionally, a lot of custom application code is typically required to glue all of these systems together. PipelineDB is an evolution of this first generation of widely used stream-processing architectures.

PipelineDB unifies **ingestion**, **computation**, and **storage** in a simple and elegant way. Using [[Postgres-XC|http://postgres-xc.sourceforge.net/docs/1_0/intro-whatis.html]] as a foundation, it leverages a fully distributed, shared-nothing relational database to store state as well as the output of continuous queries. PipelineDB's continuous query engine is implemented natively within the Postgres-XC codebase itself and as a result takes advantage of all of PostgreSQL's internals, which are very robust and mature. Using such a hardened and ubiquitous database as a foundation (rather than something newer and flashier) is a reflection of PipelineDB's fundamental design principles: **simplicity** and **pragmatism**.

Each node in a PipelineDB cluster has three fundamental types of processes running:

* **Coordinators** - handle client requests and are the only process that a client communicates directly with
* **Datanodes** - handle event ingestion and all interaction with the underlying relational database
* **Continuous queries** (CQ) - perpetually running queries whose results are typically materialized incrementally in an underlying table (we call these materialization tables [continuous views](#continuous views))

<a name="designed for" />
##### What PipelineDB is designed for

PipelineDB is designed to excel at queries that reduce the cardinality of streaming datasets. For example: summarizing granular, high-volume log data; performing computations across sliding time windows; text search filtering; geospatial analysis, etc. By reducing the cardinality of its input streams, PipelineDB can eliminate the amount of information that needs to be persisted to disk because only the output of continuous queries is stored. Much of the data that is passed through PipelineDB can thus be thought of as "virtual data".

<a name="not designed" />
##### What PipelineDB is **not** designed for

Given that CQs must be known a priori, PipelineDB is not an ad-hoc database. While the _output_ of CQs may be explored in an ad-hoc fashion, all of the data that has ever passed through PipelineDB may not be because datapoints are ideally discarded when they're no longer needed by any CQs. Additionally, if computations which cannot be expressed in SQL are needed, PipelineDB probably isn't the right tool for the job. Examples of such computations are complex online learning, collaborative filtering, graph analysis, etc.

***

<a name="ingestion"/>
### Event ingestion pipeline

The first phase of PipelineDB's query path is event ingestion. An event can be thought of simply as an arbitrary array of bytes. Loglines, JSON payloads, protocol buffers, INSERT statements, and replication log data are all examples of events. Furthermore, because of PipelineDB's flexible decoder interface virtually any format of data can easily be ingested by writing decoders. If the events in a given stream can be transformed into datapoints that resemble table rows, they can ultimately be streamed as input into continuous queries. This is one of the most powerful ideas underlying PipelineDB.

<a name="proxying" />
##### Proxying

To send an event to PipelineDB, a client connects to a coordinator process and sends it the event data over TCP/IP. The client also specifies the decoder that should be used to transform the event into a row by the server. However, the coordinator doesn't actually do any decoding. Instead, it proxies the raw events out to the available datanodes for load balancing. See [[postgres.c:exec_proxy_events|https://github.com/pipelinedb/pipelinedb/blob/master/src/backend/tcop/postgres.c#L1675]] for the high-level proxy logic, and [[stream.c:SendEvents|https://github.com/pipelinedb/pipelinedb/blob/master/src/backend/events/stream.c#L146]] for how the events are distributed and sent to the datanodes.

[[emit.c|https://github.com/pipelinedb/pipelinedb/blob/master/pipeline/emit/emit.c]] is an example of a simple event emission client.

<a name="decoders"/>
##### Decoders

A decoder is simply a function whose first argument is a `bytea`, which returns one or more rows. Decoders use PostgreSQL's [[procedural language API|http://www.postgresql.org/docs/9.3/static/xplang.html]], so they can be written in any language that it supports. Consider a trivial decoder written in SQL that takes an event, encodes it as a string, upper cases it, and wraps it in a row: 

```
CREATE DECODER upper_decoder(v bytea) RETURNS RECORD AS $$
	BEGIN
		RETURN row(upper(encode(v, 'escape')));
	END;
$$ LANGUAGE plpgsql;
```

A client could then pass the name of this decoder along with the raw events it's sending, and `upper_decoder` would be used to interpret these events before they are passed into any continuous queries. 

Types must also be applied to the decoded events' fields before they can be read by any CQs. Types can be determined if the client specified a full encoding (rather than simply a decoder); or, via [type inference](#type inference) based on the CQ's definition statement. 

<a name="encodings"/>
##### Encodings

An encoding associates types with the attributes of a decoded event. Encodings can optionally include a `DECODED BY` clause, in which case the client need only send the encoding name and the appropriate decoder will be used to interpret the event before applying the given types. If no `DECODED BY` clause is included, the client must also specify which decoder to use. As an example:

```
CREATE ENCODING page_view
(
    ts TIMESTAMP WITHOUT TIME ZONE,
    cookie VARCHAR(32),
    url TEXT
) DECODED BY json_in;
```

Events sent with the `page_view` encoding will be decoded by the JSON decoder, and the appropriate types will be applied based on the mapping between the JSON payload's field names and the encoding's attribute names.

<a name="stream buffer"/>
##### Stream buffer

Once raw events have been decoded and typed, they are ready to be consumed by all of the CQs that are interested in them. After being fully decoded, events are appended to the stream buffer, whose implementation can be found in [[streambuf.c|https://github.com/pipelinedb/pipelinedb/blob/master/src/backend/events/streambuf.c#L295]]. The stream buffer is a ring buffer of fixed total size, whose entries can be of variable size.

Since many CQs may want to read the same event, the stream buffer lives in shared memory. All processes on a given PipelineDB node share the same stream buffer. This is why the stream buffer must be of fixed size--shared memory can never be freed.

When the buffer becomes full, the next incoming event must evict an event that was appended before it. However, an event cannot be evicted unless it has been read by all of its associated CQs. A bitmap is thus attached to each event in the stream buffer. Each CQ maps to precisely one position in the bitmap, and each position in the bitmap is set to 1 when the event is appended to the buffer. When a given CQ reads an event, it sets its associated bit to 0 (see [[streambuf.c:NextStreamEvent|https://github.com/pipelinedb/pipelinedb/blob/master/src/backend/events/streambuf.c#L295]]). An event can only be evicted once all of its bitmap's bits are set to 0. The append operation will be blocked until this is the case.

***

<a name="query flow"/>
### Query flow

PipelineDB's continuous query engine works by repeatedly executing a query plan on incoming streams of data, computing partial results which are eventually merged together. This simple model allows us to re-use much of the PostgreSQL query engine, and provides an intuitive way to reason about transactionality in a streaming context. Everything is processed in microbatches.

<a name="streamscan"/>
##### StreamScan

A continuous query plan that reads from one or more streams will have a [[StreamScan|https://github.com/pipelinedb/pipelinedb/blob/master/src/backend/executor/nodeStreamscan.c]] node as one of its leaves. The simplest way to conceptualize a StreamScan node is as a sequential table scan performed on an infinite table. A StreamScan opens a reader into the stream buffer that will only see events which are relevant to the StreamScan's continuous query plan. As the StreamScan successfully reads batches of events from the stream buffer, it marks them as read by its continuous query and passes them to the parent node in the query plan.

<a name="merge requests"/>
##### Merge requests

Once a microbatch of data has been read from the stream buffer, the continuous query plan will be executed on it. Since a given CQ may be distributed across multiple hardware nodes, these partial results must be merged together. To achieve this, every CQ is controlled by a coordinator node. Remote CQ nodes will send the reduced partial results to the parent coordinator, where all of the partials are combined. However, the underlying table that backs the CQ's result may be distributed across the cluster. This backing table is called a [continuous view](#continuous views).

As a final step, the combined result must be partitioned by the coordinator based on the continuous view's `DISTRIBUTE BY` clause, and the rows are shipped out to the remote nodes they belong to for final merging with whatever data already exists in the continuous view's underlying table. 

See [[postgres.c:exec_merge|https://github.com/pipelinedb/pipelinedb/blob/master/src/backend/tcop/postgres.c#L1221]] for details on how the merge process works.

***

<a name="continuous views"/>
### Continuous views

Continuous views (CV) can be thought of as realtime materialized views. They simply store the output of continuous queries, and are updated incrementally. The following is an example of how to create a simple continuous view:

    CREATE CONTINUOUS VIEW page_view_counts AS SELECT url, COUNT(*) AS count FROM page_views

The `SELECT` statement in this CV's definition is what we've previously referred to as a continuous query, and its query plan will have a StreamScan node at its leaf. After the CV has been created, it must be activated in order for its `SELECT` statement to begin scanning the stream buffer and updating the underlying table:

    ACTIVATE page_view_counts

A CV can similarly be "paused":

    DEACTIVATE page_view_counts

To retrieve data from the CV, it can be treated like a regular relation:

    SELECT * FROM page_view_counts
    SELECT url FROM page_view_counts WHERE count > 10000
    SELECT url FROM page_view_counts WHERE url LIKE '%news.ycombinator.com%'

<a name="type inference"/>
##### Type inference

In order to make it as simple as possible for clients to send data to PipelineDB, the streams in a CV's `SELECT` statement do not need to "exist" in the sense that they require predeclared schemas. As long as the client tells the server which decoder to interpret raw events with, types can be be specified directly in the CV's `CREATE` statement using PostgreSQL's casting syntax:

    SELECT temp::double, value::smallint FROM sensor_stream

Since the server knows how to interpret the raw events from `sensor_stream` into a tuple of raw values (because the client specified a decoder), types can be applied without ever having to declare a schema for each input stream.



***
