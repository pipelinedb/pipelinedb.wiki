**[Overview](#overview)**
* [What PipelineDB is desgined for](#designed for)
* [What PipelineDB is **not** designed for](#not designed)

**[Event ingestion pipeline](#ingestion)**
* [Proxying](#proxying)
* [Encodings](#encodings)
* [Decoders](#decoders)
* [Stream buffer](#stream buffer)

**[Query flow](#query flow)**
* [StreamScan](#streamscan)
* [Merge requests](#merge requests)

**[Continuous views](#continuous views)**
* [Materialization](#materialization)
* [Push](#push)

<a name="overview"/>
### Overview

PipelineDB was conceived out a dissatisfaction with the technology currently available to build and operate realtime, streaming data pipelines. As an example, a common architecture used for streaming pipelines is Kafka feeding into Storm, which in turn writes the results of its continuous computations out to a persistent store such as HBase or Cassandra. These types of setups involve deploying and operating multiple complex data processing systems, usually across a relatively large amount of hardware. Additionally, a lot of custom application code is typically required to glue all of these systems together. PipelineDB is an evolution of this first generation of generally available stream-processing architectures.


<a name="designed for" />
#### What PipelineDB is designed for

<a name="not designed" />
#### What PipelineDB is **not** designed for
***

<a name="ingestion"/>
### Event ingestion pipeline

<a name="proxying" />
#### Proxying

<a name="encodings"/>
#### Encodings

<a name="decoders"/>
#### Decoders

<a name="stream buffer"/>
#### Stream buffer

***

<a name="query flow"/>
### Query flow

<a name="streamscan"/>
#### StreamScan

<a name="merge requests"/>
#### Merge requests

***

<a name="continuous views"/>
### Continuous views

<a name="materialization"/>
#### Materialization

<a name="push"/>
#### Push

***
