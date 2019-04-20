# Database Tech

The database will be SQLITE used in WAL mode. There will be only one writing process with the traffic specific to it by an URI. There will be a variable number of readers. This design choice leverages SQLITE design such that no one will ever be blocked.

The writer will have a special hybrid real time feature. There will be 5+ processes for single database. There will be 2+ URIs for access in read or write. The processes will be Writer, WriterCommit, Checkpointer, Reader, ReaderEnd.

### Writer:
The Writer will receive write requests, back-up requests, and anything else that needs a write lock. Assuming we are at rest and we receive a request, we will BEGIN a transaction and send a message to the WriterCommit process. We will process the request and respond. An amount of 0 to N other requests come in and are processed the same. We will then get a request from the WriterCommit after a specified amount of time and we will then COMMIT the transaction go to the rest state and send a message to Checkpointer to begin his work. Haveing an transaction open allows the Writer to be extremely fast.

### Checkpointer
The Checkpointer will be "unblocked" upon the Author doing a write. He will then immediately block on a timed wait for the configurable period. At the end of the period he will access the non-blocking data structure and complete all the writes that have accumulated while he was waiting. This is because for SQLITE doing block writes extremely fast.

BEGIN IMMEDIATE

Write prepared statements

................

COMMIT

After this is finished the published then blocks on the first condition (Author doing a write). 

### Reader(s):
The reader process(es) will process input and immediately do the read. Since we are in WAL mode with one writer this read request should never block*. 

The only optimization here is that there can be prepared statements that can be used without being recreated. Using prepared statements without recreating them brought 10,000 reads down to ~2.4 seconds. Recreating them each time gets you about ~3.5 seconds. You can get down to ~2.1-2.2 by using a long running transaction(BEGIN...END), but with reads and WAL mode this causes an unintended side effect. In WAL mode there is no blocking for reads, however long running read transactions pose a threat to the ability to Checkpoint the WAL log. Lots of small reads are less of a threat because they should quickly move to the latest version of the WAL or back to the DB, READ_LOCK(0), once the WAL is completely Checkpoint-ed.