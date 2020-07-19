# Problems with Replication

Already my very first tests on CouchDB replication failed miserably.  5 documents were not replicated with no trace of any evidence, why.

CouchDB follows the least-expected-result principle here.  Hence:  CouchDB replication cannot be used at all.

## No proper way to retrieve replication state

First: You need to know the `replication-id` to retrieve the state.  Then you find the state stored as `_local` document of a DB (`/{DB}/_local/{replication-id}`) on both sides:

```
{
   "_id" : "_local/6ce40bf24f9b6192932681bb127aa00b",
   "_rev" : "0-12",
   "history" : [
      {
         "doc_write_failures" : 5,
         "docs_read" : 246778,
         "docs_written" : 246773,
         "end_last_seq" : "377960-g1AAAACheJzLYWBgYMpgTmEQTM4vTc5ISXIwNDLXMwBCwxyQVCJDUv3___-zMpiTGJgeyOQCxdiTEo2Tk40NsOnBY1IeC5BkaABS_-EGPvEBG2hhYJxomGqOTWsWAFReKqA",
         "end_time" : "Sun, 19 Jul 2020 13:46:40 GMT",
         "missing_checked" : 246778,
         "missing_found" : 246778,
         "recorded_seq" : "377960-g1AAAACheJzLYWBgYMpgTmEQTM4vTc5ISXIwNDLXMwBCwxyQVCJDUv3___-zMpiTGJgeyOQCxdiTEo2Tk40NsOnBY1IeC5BkaABS_-EGPvEBG2hhYJxomGqOTWsWAFReKqA",
         "session_id" : "a4e9b516888297a6166f785b29045c81",
         "start_last_seq" : 0,
         "start_time" : "Sun, 19 Jul 2020 13:40:57 GMT"
      }
   ],
   "replication_id_version" : 4,
   "session_id" : "a4e9b516888297a6166f785b29045c81",
   "source_last_seq" : "377960-g1AAAACheJzLYWBgYMpgTmEQTM4vTc5ISXIwNDLXMwBCwxyQVCJDUv3___-zMpiTGJgeyOQCxdiTEo2Tk40NsOnBY1IeC5BkaABS_-EGPvEBG2hhYJxomGqOTWsWAFReKqA"
}
```

But how to find this `replication-id`, here `6ce40bf24f9b6192932681bb127aa00b`?

- Either by guessing as ordinary user.  Retrieve `/{DB}/_local_docs` and then guess which one it is.

- Or by guessing as administrator:
  - Retrive the replication using `/_replicator/_all_docs` to get the `KEY`
  - Then retrieve `/_scheduler/docs/_replicator/{KEY}`

```
{
   "database" : "_replicator",
   "doc_id" : "{KEY}",
   "error_count" : 0,
   "id" : "6ce40bf24f9b6192932681bb127aa00b+continuous",
   "info" : {
      "changes_pending" : 0,
      "checkpointed_source_seq" : "377960-g1AAAACheJzLYWBgYMpgTmEQTM4vTc5ISXIwNDLXMwBCwxyQVCJDUv3___-zMpiTGJgeyOQCxdiTEo2Tk40NsOnBY1IeC5BkaABS_-EGPvEBG2hhYJxomGqOTWsWAFReKqA",
      "doc_write_failures" : 5,
      "docs_read" : 246778,
      "docs_written" : 246773,
      "missing_revisions_found" : 246778,
      "revisions_checked" : 246778,
      "source_seq" : "377960-g1AAAACheJzLYWBgYMpgTmEQTM4vTc5ISXIwNDLXMwBCwxyQVCJDUv3___-zMpiTGJgeyOQCxdiTEo2Tk40NsOnBY1IeC5BkaABS_-EGPvEBG2hhYJxomGqOTWsWAFReKqA",
      "through_seq" : "377960-g1AAAACheJzLYWBgYMpgTmEQTM4vTc5ISXIwNDLXMwBCwxyQVCJDUv3___-zMpiTGJgeyOQCxdiTEo2Tk40NsOnBY1IeC5BkaABS_-EGPvEBG2hhYJxomGqOTWsWAFReKqA"
   },
   "last_updated" : "2020-07-19T13:40:57Z",
   "node" : "couchdb@127.0.0.1",
   "source" : "http://127.0.0.1:5984/{SOURCE}/",
   "source_proxy" : null,
   "start_time" : "2020-07-19T13:40:57Z",
   "state" : "running",
   "target" : "http://127.0.0.1:5984/{TARGET}/",
   "target_proxy" : null
}
```

See the `"id" : "6ce40bf24f9b6192932681bb127aa00b+continuous"`?  Well, it looks like (that is my guess) that it's everything up to but not including the `+` (I did not find any information about this in the CouchDB documentation).

Also see the `info.doc_write_failures` is set to 5?  Nice?

Not!  Because there is no trace of any information which documents failed and why they failed.  Nope, the couchdb-logging is not a valid place where this information could be found, because this is not retrievable via the web API and needs `root` access to the machine.  No way!

Note:

- 4 of the missing docs were design documents.  However 1 design document was replicated with no information why the other 4 failed.
- I was unable to locate the problems in the couchdb-log.  It's simply quite too big and busy.
- I also think, one document was simply too big to be replicated