This document discusses each major component of the query path, from client requests down to query execution. Thus it is effectively a breadth-first tour of the code base. 

### Client request

The lifecycle of a query begins when a client issues a request to the server. PostgreSQL uses a simple message format: a message's first byte indicates its type (e.g. query, row transfer, open cursor, etc.), and its second byte specifies its length. The message body is then encoded in whatever format is associated with the given message type. Have a look at some of the [[message types that PostgreSQL uses|http://www.postgresql.org/docs/9.4/static/protocol-message-formats.html]].

The message types used by clients are wrapped in a library called [[libpq|http://www.postgresql.org/docs/9.4/static/libpq.html]]. Its prototypes can be found here: [[https://github.com/pipelinedb/pipelinedb/tree/master/src/include/libpq|https://github.com/pipelinedb/pipelinedb/tree/master/src/include/libpq]].

Each cient request is serviced by a single process. Since PostgreSQL is a single-threaded system, all concurrency happens at the process level. A client can obtain its backend process in one of two ways:

* There is already a backend process running that isn't busy so it connects to the client. Running backend processes [[continuously try to read new incoming messages|https://github.com/pipelinedb/pipelinedb/blob/master/src/backend/tcop/postgres.c#L4509]] when they're not actually processing a query, so a process that's not doing any work can pick up a client's request.

* No backend processes are available, so a [[new one is forked|https://github.com/pipelinedb/pipelinedb/blob/master/src/backend/postmaster/postmaster.c#L1712]] by the postmaster process. The postmaster is essentially a proxy server as well as a supervisor for its children processes.

### Parser
### Analyzer
### Planner
### Executor
### Client response