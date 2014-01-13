Continuous queries on volatile datasets.

[[Development flow|Development flow]]

[[Development gotchas|Development gotchas]]

[[Brainstorm|Brainstorm]]

[[Exploratory questions|Exploratory questions]]

[[Continuous ACID|Continuous ACID]]

[[Stream-to-query flow|Stream-to-query flow]]

## Major components

### Decoder

The decoder is responsible for decoding incoming events into a format that can be written directly to a stream. Events can be JSON, protobufs, byte-delimited tuples, or arbitrary byte arrays.
### Streams

Streams are just regular tables that are constantly having events appended to them. Queries can be run on streams and tables as if they were regular tables.

### Query engine

The continuous query engine receives relevant events as they arrive, updating the appropriate query results immediately.