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

####Streaming JOINs

Streaming joins are logically equivalent to joining infinitely large tables, so not surprisingly they can become incredibly complex and are an active area of research. Based on our extensive conversations with companies, streaming joins aren't as important as things like continuous windowing and aggregation, so we're not going to spend time on them for the alpha. 

Additionally, in order to make streaming joins feasible we will need to impose certain constraints such as temporal restrictions and other optimizations. Understanding how companies are using PipelineDB and what they need or don't need will help us implement streaming joins in a way that makes sense.

**Note:** streaming joins are a higher priority than transactionality, so if we have the time we may ship very minimal join support in the alpha.

***

## Core

***

## Windowing

***

## Push

***