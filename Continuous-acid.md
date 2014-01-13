We'll need to handle some unique scenarios to maintain ACID in the context of continuous queries and event ingestion. For example:

**1) A tuple failing on 1 of n continuous queries**

It may be best to associate a bitmap with each tuple, where each position in the map corresponds to a query that it has successfully been processed by. On recovery, from the WAL we'd know which queries still need to see a given tuple.

**2) A tuple not being processed by all queries before a crash**

**3) How do we roll back the changes to the result of a continuous query if we need to?**

**4) When do we "ack" an event? After it's successfully been processed by all queries? How do we signify an ack?**

