# Database Tech

The database will be SQLITE used in WAL mode. There will be only one writing process with the traffic specific to it by an URI. There will be a variable number of readers. This design choice leverages SQLITE design such that no one will ever be blocked.

The writer will have a special hybrid real time feature. There will be 5+ processes for single database. There will be 2+ URIs for access in read or write. The processes will be Writer, WriterCommit, Checkpointer, Reader, ReaderEnd.

### Writer:
The Writer will receive write requests, back-up requests, and anything else that needs a write lock. Assuming we are at rest and we receive a request, we will BEGIN a transaction and send a message to the WriterCommit process. We will process the request and respond. An amount of 0 to N other requests come in and are processed the same. We will then get a request from the WriterCommit after a specified amount of time and we will then COMMIT the transaction, go to the rest state and send a message to Checkpointer to begin his work. Having an transaction open allows the Writer to be extremely fast.

### WriterCommit:
The WriterCommit process will send a commit message to the Writer so he will commit his transaction after a configurable amount of time. This allows for writes to be batched together into the WAL.

### Checkpointer
The Checkpointer will be "unblocked" upon the Writer or Reader sending a message. He will then immediately try to checkpoint the WAL followed by block on a timed wait for the configurable period. He needs to run after both Reader and Writer because there could be a read lock blocking a checkpoint or log growth. The Checkpointer is what gives us power loss durability once his job is done. 

### Reader(s):
The reader process(es) will process input and immediately do the read. Since we are in WAL mode with one writer this read request should never block*. 

The only optimization here is that there can be prepared statements that can be used without being recreated. Using prepared statements without recreating them brought 10,000 reads down to ~2.4 seconds. Recreating them each time gets you about ~3.5 seconds. You can get down to ~2.1-2.2 by using a long running transaction(BEGIN...END), but with reads and WAL mode this causes an unintended side effect. In WAL mode there is no blocking for reads, however long running read transactions pose a threat to the ability to Checkpoint the WAL log. Lots of small reads are less of a threat because they should quickly move to the latest version of the WAL or back to the DB, READ_LOCK(0), once the WAL is completely Checkpoint-ed.

### ReaderEnd(s):
The ReaderEnd process will send a commit message to the Reader so he will end his transaction after a configurable amount of time. Batching writes allows less locks to be taken. Currently looking at 300ms.