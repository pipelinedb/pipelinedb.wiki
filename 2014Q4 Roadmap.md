## Overview

The major goal for Q4 is to ship a minimal alpha release. Dozens of big name brands and hudreds of smaller shops are eagerly awaiting our alpha release, and we now have the resources to get it to them. Our focus will be on completing the implementation of a small number of stable and performant features instead of aiming for a wider breadth of less stable functionality. The work required to complete the alpha release is discussed below, broken down by each major component.

***

## Excluded

What we decide to not spend time on is just as important as what we do focus on, and we've decided to exclude a couple of major components from the alpha:

#### Clustering

We originally decided to base PipelineDB off of Postgres-XC, a shared-nothing clustered version of PostgreSQL. However, it became clear that the product wasn't mature enough to use as a foundation for another immature product. We ultimately made the decision to use the much more stable and simple Postgres 9.4 as a foundation, which doesn't have built-in clustering. As a result the PipelineDB alpha will run as a single-server system, which should still be sufficient for most uses because of our continuous query model.

#### End-to-end transactionality

Full transactionality adds too much unnecessary complexity to what no one is expecting to be a production-stable release. It also isn't even clear to us yet how important transactions are going to be in a high-velocity, streaming context. Companies may not event care about full end-to-end transactions so we're mostly leaving them out of the alpha. Incremental updates to continuous materialization tables are transactional, but event ingestion and partial query result generation are not. This results in three relatively minor data loss scenarios:

* A crash occurrs after `n` events have been appended to the stream buffer, and these `n` events are never read by any CQs.

* A crash occurrs after a partial result from a batch containing `n` events has been computed, but before it is sent to the combiner for disk syncing.

* A crash occurrs after a partial result from a batch containing `n` events has been computed and received by a combiner but before it is synced to disk.

Each of these occurrences effectively results in the loss of `n` events.

***

## Core

#### ~~Analyzer/planner~~

The analyzer and planner must be adapted to work with relations that don't exist. Currently they both rely heavily on the catalog to generate their output, but CQs may be run on streams that don't exist in the catalog:

    -- stream doesn't exist in the catalog
    CREATE CONTINUOUS VIEW cv AS SELECT url::text FROM stream WHERE url LIKE '%some/url%' 

For such queries, we need to infer from the target list all of the relevant information that is usually pulled from the catalog.

#### Query nodes

A number of query nodes must be adapted for repeated execution by the continuous executor:

* `nodeAgg.c`
  * We must take into consideration all forms of [[aggregation syntax|http://www.postgresql.org/docs/9.1/static/sql-expressions.html#SYNTAX-AGGREGATES]] that make sense for CQs
* `nodeWindowAgg.c`
* `nodeLimit.c`
* `nodeSort.c`
* `nodeSubplan.c`
* `nodeSetOp.c`
* `nodeUnique.c`
* `nodeSubqueryscan.c`
* `nodeAppend.c`
* `nodeGroup.c`
* `nodeMaterial.c`

The nodes that have been excluded from this list are mainly join and index scan nodes, which aren't relevant to the alpha. There are a few query nodes that will likely be useful in the future but aren't a high priority right now:

* `nodeRecursiveunion.c`
* `nodeCtescan.c`
* `nodeForeignscan.c`
* `nodeFunctionscan.c`

#### Functional coverage (phase 0)

The functions that potentially need to be adapted to work in a continuous, incremental context are functions that operate on ranges of input rows. Namely, this includes the [[window|http://www.postgresql.org/docs/9.4/static/functions-window.html]] and [[aggregate|http://www.postgresql.org/docs/9.4/static/functions-aggregate.html]] functions. Note that there is some overlap between each phase of the alpha functional coverage. The window implementation (phase 1) will know how to **remove** information from aggregate results, whereas the core implementation (phase 0) will only know how to advance aggregate results forward.

The functions that must be adapted to work with the CQ engine are:

* **Simple group**
 * ~~`avg`~~
 * ~~`array_agg`~~
 * ~~`bit_and`~~
 * ~~`bit_or`~~
 * ~~`bool_and`~~
 * ~~`bool_or`~~
 * ~~`count`~~
 * ~~`every`~~
 * ~~`json_agg`~~
 * ~~`json_object_agg`~~
 * ~~`max`~~
 * ~~`min`~~
 * ~~`sum`~~
 * ~~`xmlagg`~~

* **Statistics group**
 * ~~`corr`~~
 * ~~`covar_pop`~~
 * ~~`covar_samp`~~
 * ~~`regr_avgx`~~
 * ~~`regr_avgy`~~
 * ~~`regr_count`~~
 * ~~`regr_intercept`~~
 * ~~`regr_r2`~~
 * ~~`regr_slope`~~
 * ~~`regr_sxx`~~
 * ~~`regr_sxy`~~
 * ~~`regr_syy`~~
 * ~~`stddev`~~
 * ~~`stddev_pop`~~
 * ~~`stddev_samp`~~
 * ~~`string_agg`~~
 * ~~`var_pop`~~
 * ~~`var_samp`~~
 * ~~`variance`~~

* **Window group**
 * ~~`cume_dist`~~
 * ~~`dense_rank`~~
 * ~~`percent_rank`~~
 * `percentile_cont`
 * ~~`percentile_disc`~~
 * ~~`rank`~~

* **Geospatial group**
 * `ST_Accum`
 * `ST_Collect`
 * `ST_Extent`
 * `ST_Extent3D`
 * `ST_MakeLine`
 * `ST_MemUnion`
 * `ST_Polygonize`
 * `ST_Union`

#### Deliverables

* Passing tests that verify the analyzer and planner properly infer types from nonexistent streams
* Passing tests for running CQs involving every node type listed above
* Passing tests for running CQs involving all functions listed above
* Passing tests that verify CQs run successfully without failures over extended periods of time


***

## Windowing

Continuous queries over sliding time windows are a highly attractive capability of a streaming system, which is why they are a critical area of focus for our alpha release. Furthermore, windowed queries are much more natural and relevant in the context of a continuous query engine. As data is constantly flowing through continuous queries, the engine has the opportunity to remove data from the window as soon as it falls outside of it, without having to rerun an entire query as one would do with a batch system.

Windowed queries allows users to have always up-to-date answers to questions such as:

* "How many errors have occurred in the last 10 seconds?"
* "How many impressions were served on this url in the last 24 hours?"
* "What is the 99th percentile request latency over the last 5, 20, and 60 minutes?"
* "What is the CPU load of each of my servers over the last 5, 10, and 15 minutes?"

Answering such questions with batch queries requires storing highly granular data in the database and then querying it, which is slow, inefficient, and accumulates stale data over time. With continuous queries, the only information that needs to be stored in the database is the information that is directly relevant to the window in question, because it can be incrementally updated as new data flows in and out of the window.

#### Arrival ordering

One important design consideration is that we will use **arrival** timestamps of events to determine which windows they fall within. Using user-supplied timestamps introduces far too much complexity and opportunities for confusion and unexpected behavior.

#### Generic windowing infrastructure

The windowing infrastructure's most fundamental responsibility is to provide the following high-level interface:

    update_result(query_state, query_result, current_time)

This windowed query result update will probably need to happen in potentially three ways:

* On each continuous query execution
* At query result read time
* In a background task

#### Functional coverage (phase 1)

The following functions will need to be adapted to work with continuous windows:

* **Simple group**
 * ~~`avg`~~
 * ~~`array_agg`~~
 * ~~`bit_and`~~
 * ~~`bit_or`~~
 * ~~`bool_and`~~
 * ~~`bool_or`~~
 * ~~`count`~~
 * ~~`every`~~
 * ~~`json_agg`~~
 * ~~`json_object_agg`~~
 * ~~`max`~~
 * ~~`min`~~
 * ~~`sum`~~

* **Statistics group**
 * ~~`corr`~~
 * ~~`covar_pop`~~
 * ~~`covar_samp`~~
 * ~~`regr_avgx`~~
 * ~~`regr_avgy`~~
 * ~~`regr_count`~~
 * ~~`regr_intercept`~~
 * ~~`regr_r2`~~
 * ~~`regr_slope`~~
 * ~~`regr_sxx`~~
 * ~~`regr_sxy`~~
 * ~~`regr_syy`~~
 * ~~`stddev`~~
 * ~~`stddev_pop`~~
 * ~~`stddev_samp`~~
 * ~~`string_agg`~~
 * ~~`var_pop`~~
 * ~~`var_samp`~~
 * ~~`variance`~~

* **Window group**
 * `cume_dist`
 * `dense_rank`
 * `first_value`
 * `lag`
 * `last_value`
 * `lead`
 * `nth_value`
 * `ntile`
 * `percent_rank`
 * `percentile_cont`
 * `percentile_disc`
 * `rank`
 * `row_number`

#### Deliverables

* ~~Passing tests that verify read-time invalidation of windowed CQ data~~
* Passing tests for running windowed CQs involving every node type listed in this section
* Passing tests for running windowed CQs involving all functions listed above
* Passing tests that verify windowed CQs run successfully without failures over extended periods of time

***

## ~~Streaming JOINs~~

Joins are an integral component of any SQL datastore, so we are going to make sure we ship the alpha with reasonable streaming join support. However, we don't get streaming joins for free just because PostgreSQL has full-featured table joins: joins involving streams are fundamentally different from table-table joins. In the worst case, joining two streams together is logically equivalent to joining two infinitely large tables, which is clearly nontrivial. There are two classes of streaming joins we'll need to support:

#### Stream-stream joins

Stream-stream joins involving joining multiple streams together based on some criteria. This can be extremely complex to implement in a real time fashion, but it becomes powerfully simple with SQL. For example,

Go back in time to look at which impressions caused a user to click:
```
SELECT impressions.user::char(32) AS user, 
impressions.ts::timestamp as imp_time, 
clicks.ts::timestamp as click_time, clicks.url::text FROM 
impressions JOIN clicks ON impressions.user = clicks.user;
```
Figure out if one of our impressions caused someone to visit a checkout page, e.g. buy something:
```
SELECT impressions.user::char(32), pageviews.url::text 
FROM impressions JOIN pageviews 
ON impressions.user = pageviews.user 
WHERE pageviews.url LIKE '%checkout%' 
AND impressions.ts::timestamp < pageviews.ts::timestamp
```

These types of joins will probably involving designing some sort of efficient "join store" that premptively stores the minimal amount of information that later events may possible need to join on.

#### Stream-table joins

Stream-table joins involve joining stream data on traditional table data. These types of joins will likely end up being more useful than stream-stream joins, and also less complex to implement. Stream table joins effectively allow users to keep streaming event sizes to a minmum by augmenting high-velocity event data with slow-changing table data.

For each day, count the number of users who take some action within 5 minutes of signing up:
```
SELECT date_trunc('day', clock_timestamp()) AS day, COUNT(*)
FROM activitystream JOIN userdata 
ON activitystream.id::integer = userdata.id;
WHERE activitystream.action = 'some_action'
AND userdata.created_at >= clock_timestamp() - interval '5 minute'
GROUP BY day;
```

Count the number of login attempts each hour by blacklisted hosts from a dynamically changing blacklist:

```
SELECT date_trunc('hour', clock_timestamp()) AS hour, COUNT(*)
FROM loginstream JOIN blacklist ON
loginstream::ip = blacklist::ip
GROUP BY hour
```

#### Constraints

We'll likely need to enforce, or at least strongly encourage, certain constraints to make streaming joins feasible. In particular, stream-stream joins approach impossible if there is no temporal component to the join query. For example, given the above query that joins impressions on checkout page visits, what if the check out happened one day after the impression, or one year? The data we need from the original impression to join on the check out event would need to be kept for the entire period of time leading up to the check out. With thousands or millions of users, it's easy to see how this intermediate state required for stream-stream joins could become inhibiting in its sheer size, not to mention the cost of sifting through it in real time. 

We will thus need to identify the constraints to enforce and warnings to communicate to users in order to make it difficult for them to get themselves into trouble.

#### Deliverables
* ~~Explicit enumeration of all constraints we impose on stream-stream and stream-table joins~~
* Tests verifying that stream-stream joins work with reasonable performance
* ~~Tests verifying that stream-table joins work with reasonable performance~~
* ~~Tests verifying that stream-stream and stream-table joins perform as close to constant as possible over long periods of time~~