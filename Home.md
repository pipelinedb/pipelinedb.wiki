Continuous queries on volatile datasets.

[[Brainstorm|Brainstorm]]

## Major components

### Marshaller

The marshaller is responsible for decoding incoming events into a format that can be written directly to a stream. Events can be JSON, protobufs, byte-delimited tuples, or arbitrary byte arrays. Marshallers can also pull events in from any data source.

### Streams

Streams are just regular tables that are constantly having events appended to them. Queries can be run on streams and tables as if they were regular tables.

### Query engine

The continuous query engine receives relevant events as they arrive, updating the appropriate query results immediately.