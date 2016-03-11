This is a collection of answers to some of the critical questions that have arisen while learning PipelineDB's underlying code base.

**What is the wire protocol for communication between clients and the Postgres server?**

Each message is prefixed by a single byte, which specifies the message type. See http://www.postgresql.org/docs/8.3/static/protocol-message-formats.html for descriptions of the various message types. See `src/interfaces/libpq/fe-exec.c` for some examples of how messages are constructed.

**Where is the Postgres server's main loop?**

    PostgresMain() at postgres.c:4,432

**How are tuples retrieved from raw bytes on disk?**

Here's an example of a stack trace from a sequential scan being executed:

    	ReadBufferExtended() at bufmgr.c:227 0x6563b7	
	    heapgetpage() at heapam.c:236 0x47637a	
	    heapgettup_pagemode() at heapam.c:636 0x4768b5	
	    heap_getnext() at heapam.c:1,333 0x478546	
	    SeqNext() at nodeSeqscan.c:66 0x5a744b	
	    ExecScanFetch() at execScan.c:82 0x595af9	
	    ExecScanFetch() at execScan.c:108 0x595af9	
	    ExecScan() at execScan.c:132 0x595af9	
	    ExecSeqScan() at nodeSeqscan.c:113 0x5a749f	
	    ExecProcNode() at execProcnode.c:408 0x58e7c8	
	    ExecutePlan() at execMain.c:1,404 0x58c000	
	    standard_ExecutorRun() at execMain.c:306 0x58c000	
	    PortalRunSelect() at pquery.c:1,039 0x67b7b6	
	    PortalRun() at pquery.c:855 0x67cc30	
	    exec_simple_query() at postgres.c:1,145 0x679386	
	    PostgresMain() at postgres.c:4,432 0x679386	
	    BackendRun() at postmaster.c:3,805 0x638d3f	
	    BackendStartup() at postmaster.c:3,490 0x638d3f	
	    ServerLoop() at postmaster.c:1,466 0x638d3f	
	    PostmasterMain() at postmaster.c:1,226 0x639991	
	    main() at main.c:199 0x45f6e7	

**What is a `TupleTableSlot`?**

It's a container for a `HeapTuple` used by the executor. For a thorough description, see `src/include/executor/tuptable.h`. Often, two pointers to `TupleTableSlots` will be passed to query execution functions (e.g. `ExecInsert(TupleTableSlot *slot, TupleTableSlot *planslot ...)`. In such cases, `slot` contains an input tuple such as a row being inserted, and `planslot` is a slot for a tuple returned by the node in the query plan that's being executed. 

**What is a `HeapTuple`?**

It's an in-memory representation of a row. A `HeapTuple` is a pointer to a `HeapTupleData`, which contains references to a tuple's header (column names) and raw data. Ultimately, it wraps an ordered array of bytes which describe the tuple's data.