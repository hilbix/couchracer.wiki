> This compares CouchDB to MongoDB a bit

# CouchDB advantages

## Versioning

A strength of CouchDB is replication?  I do not think so.  Because I had a very bad first experience with the builtin replication.  AFAICS CouchDB replication is not stable enough to be used in Production successfully.  It must be closely monitored and you must inspect the (very hidden) replication state very carefully.  Not a well designed feature (Faucet misses some big red blinking warning signs on replication errors, but nope, no trace of any well done error reporting).

But Versioning is a key feature, which allows to implement replication on your own.  As it is probably done with PouchDB, the JS side of Couch.

And this here, the CouchRacer, is entirely based on this feature.  Something you will miss on MongoDB in a similar fashion.  (You can implement it yourself, but then, well, you did it on your own which is prone to freaky bugs.)

> CouchRacer is my idea to get some stable way of Replication with an automated central replication error reporting


## Views

Views of CouchDB are incredibly powerful.  And they are the first step of Map/Reduce also.

With Views I do no more need an index because Views are like an index on steroids.  And they are so much more.  Ever thought about indexing with MongoDB?  Yes, it works, but as with SQL indexes are more like a PITA.  Especially when it comes to Foreign Keys.

With Views you can define (easily!), which parts of a document goes into it.  One document can create even more than one entry,
this is so incredible powerful, that I do not want to miss that, right from the start.

However in CouchDB there is nothing like a Foreign Key construct.  It is even not possible with Views to reference another database, or even another view.

> CouchRacer is my idea to get rid of exactly this disadvantage!
>
> - Implement something like a Foreign Key construct
> - And be able to combine views from multiple databases
> - Allow lookups to other documents when creating a view

## Web based

For some it might be a disadvantage.  But I see this as a major advantage.  Because there is no proprietary protocol, things like JavaScript can directly talk to CouchDB.

This again is incredibly powerful.  So powerful, that you must make sure to not expose this feature to the outside.  Hence CouchDB must not listen to something else than localhost!  Which is very similar to MongoDB.  You won't want to expose such beasts to the public, ever.

But when it comes to scripting, it is extremely easy to script CouchDB, as there are so powerful tools out there like `curl`.  Wait, what?  `curl` isn't powerful!  But in combination with CouchDB it is!


# Additional CouchDB features

## Shards

I haven't looked into this, but I think this is also a very interesting and powerful feature for the future.

As scaling a database always is a thing, being able to partition the database this way seems very logical and easy to do.

It seems not to be as convenient as with MongoDB, but I really haven't looked into that feature in MongoDB yet, too.

Hence this will be left to the future.  But AFAICS CouchDB scales as well as MongoDB might scale.


## Attachments

Attachments are additional files attached to a document.

Well, while they might come handy, I doubt I need them.  Attachments can be easily stored in FileSystem as well
and retrieved by other means (i.E. NginX is good in providing static files, portions of them an to maintain the access rights,
if you know how).  I really do not want something like an Ubuntu.ISO-File being stored in the database.
Same is true for images, like small user avatars or similar things.

What I want is to be able to manage on-disk files through database operations.

> And that is exactly what CouchRacer should be able to do.  Keep the on-disk image store consistent to the database and vice versa:
>
> - User uploads an Avatar via some WebForm?  CouchRacer detects the FileSystem change and updates the database accordingly.
> - User deletes the Avatar in the User settings via the Database?  CouchRacer sees the delete and removes the Avatar image on Disk.
> - You need to transfer such files to different locations, for example game, forum and community pages?
>   - CouchRacer A detects file changes and updates some intermediary table.
>   - CouchRacer B then sees the change and pulls these files.


## Indexes

I do not think I need indexes ever again thanks to the more powerful Views.

And with Multi Views this can be extended to views over several databases as well.


# Missing features

## Geospacial Search Index

You cannot search in a geospacial sense.  MongoDB has something builtin for this.  CouchDB has not.

> I have no plan to add such a feature to CouchRacer.
>
> For now I really have no idea why I could need Geo features.  Because it is a bit limited.
>
> Geo is Geo, so it is probably linked to Earth's surface.  That's quite sad, as I'd like to do searches in 3 or more dimensions as well.
> Which might be surfaces of some higher dimensional object.  So when it comes to geospacial I always think of some generalized thingie.
>
> Might be because of my mathematical background.  But when it comes to this, I am pretty sure, I need it for more than just 2 dimensions
> on a somewhat bigger waterball.  Also I'd like to add the time axis, and define the geometry of the search as well.
>
> I really have no idea if such a search index exists anywhere.  But I am pretty sure I can implement it if I need it.  Somehow.
> And this does not need to be a feature of the Database then.  It can be implemented on-top with CouchDB with easy update,
> thanks to versioning.  And probably with the help of CouchRacer as well.  Sure.


## Multi Views

Views are restricted to one Database on one CouchDB.  Well, this is good for the parallelization of things like Map/Reduce.
But it is a PITA if it comes to Application Logic.

You do not want to implement this on your application.  Rather you want to provide this feature from your database or some middleware.
In that case you want to know that this is more than just stable.  It must be a robust building block.  It must not break, ever.

If you ever worked with ETL and wanted to join two different database instances from some different products, you probably know what I mean.

Data consistency.  You can be happy if a higher fraction of records relate together.  But you will see trainloads of garbage records, which just do not fit into a schema or together.  This is where crude heuristics start to pour in and this is where the pain starts.

There are very high level tools out there to handle this.  Easy to use, but complex to apply to your data.

> CouchRacer will add this.  It will be able to have multiple legs in multiple databases and join the data from there based on RuleSets.
>
> The important part here are CouchDB views.  These will make it easy to detect things which join perfectly and sort out all those, which don't.  Incrementally.
>
> As this is how CouchDB's views are designed and CouchRacer will work.  You change some rule and will nearly instantly see,
> what changes.  Well, the rule might take some time to apply.  But you can see the changes nearly instantly when you watch some
> properly done views on the intermediary tables on which CouchRacer operates.


## Security Separation

When you use CouchDB, you will tend to put everything in one big and ugly data store.  As this is how CouchDB works.

There simply is no good way to separate things, in case you want to access it.

If it's really perfectly separated, then this might be easy to do.  But if I think of modern IT, I do not see that things are separated well.  They get integrated.

Now you have two choices:

- Map the integrated things into separate things and handle them separately in your application
- Or integrate the separated things by other means and keep the data in your application integrated.  Updates then must flow back into the separated models.

> CouchRacer is there to help with doing the latter.
>
> The idea is, that you create links between records in different databases.  Then, when an application updates some integrated record,
> the RuleSets automatically updates the other side as well.  Thanks to revisions of CouchDB this cannot fail.
>
> There might be a conflict.  But conflict handling is built into CouchDB already, so all you need to do is to enable your application
> parts to handle such conflicts!
>
> For example if some player changes his name, simultaneously in the Forum and in the Game, but chooses two different writings
> (perhaps due to UTF-8, both look the same but use different code-points) then you have a conflict in one of the separated databases.
>
> No big problem.  The next time this conflict can be presented to the user at login time:  "There is a name mismatch,
> chose which one to survive".  Easy and convenient.

## Consistent Online Backups on Distributed Databases

How do you consistently backup a 1 EiB database distributed to hundreds of DataCenters over the world?

You don't.  Because this takes months to do so and you probably will need several hours of downtime to get the last piece of consistency.

However you want to have a backup.  Best a backup with snapshots and points in time.  And those snapshots should be consistent.  Always.
And these backups must not harm production.  Right?

- Online
- Consistency
- Backup (which is complete)

Choose 2, as you cannot have all 3 at the same time in a distributed world.

- If you want to have an Online Backup, simultaneously taken in different parts of the world, you lose Consistency.
- If you want to have a Consistent Backup, you must do this Offline.  Offline time can be minimized, but there must be some
  point in time where all databases are calm and consistent with all transaction finished and no incomplete transactions open.
- If you want your Databases to be always Online (responsive) and Consistent, the you cannot have a complete (consistent) backup.

But with an Online Backup which is able to handle the time component, you will get very near this feature.

The idea is to take some backup on all locations at the same global time.  And then record what happened to the data
afterwards which was not finished at the time of the backup.  This works with minimal workloads.  But this does not work
in a world, where things break, and are nearly never in a perfect state.  Where replications are lacking behind and
some connections might be down currently.  With some effort you can come quite near this.  But that is difficult.

> CouchRacer is not directly meant to help with this.
>
> But CouchRacer will get another feature.  This will be file/database synchronization.  Simply because this is the way I think of things.
>
> CouchRacer will be able to load files into the database.  Files which you then can backup.  Or put into some `git` repository if you like.
>
> An important thing will be, that CouchRacer shall be able to do the reverse as well.  So if something is changed in the database,
> it can write those changes into files, too, and replay all this later again.  Think of exports which are not database files like an
> SQL dump, but really independent files which can, with the help of ETL, re-create the database entirely.
>
> I want to be able to provide two ways of bi-directional FileSystem synchronization for documents:
> "whole document" or "changes to the original".
>
> And I want to be able to create something like an external logging.  That is "sequential changes in the database".
> Where these changes are incremental.
>
> Combined you will get something like "full, differential and incremental backup".  Not exactly,
> because the "full and differential" parts are document based while "incremental" is database based.
>
> And the rest, the views and intermediate tables?  You do not need backups for them as you can algorithmically reconstruct them
> while (or after) the data is loaded.  This is the power which comes with CouchDB, not CouchRacer.


# Other notes

CouchDB is written in Erlang.

- Erlang is a very stable language.  Several common programming errors in other languages simply cannot be expressed in Erlang.
- Erlang scales.  This is a very basic feature of the Erlang runtime.
  - So you have not only a way to scale your database on database level, you can do this on the runtime level as well.
    (I doubt I ever need that, but it is good to know there is a known standard way to do so!)
- Erlang is designed for "no downtime".  You can migrate entire Erlang nodes while they are active.  This is an Erlang basic feature.
  - I have no idea if that applies to the Linux Erlang Runtime and CouchDB in particular.  But perhaps it comes very close.

> CouchRacer, OTOH, will be written in Python.  But all state information will be kept in CouchDB:
>
> - Zero Configuration.  All you need to give CouchRacer is the local URL of the CouchRacer's Database in CouchDB.
> - Single Shared Database.  All CouchRacer instances can share the same Database (which can be replicated, BTW.)
> - Easy Restore or Seed.  You will be able to restore CouchRacer's Database using CouchRacer with some easy Database Transaction.
> - Fully Interruptible.  CouchRacer will be built based on unreliable Web.
>   Hence sudden deaths or reboots, connection breaks and similar will do no harm as long as CouchDB is kept intact.
>
> Note that there is configuration within CouchRacer's Database.  Of course.  But this usually is added on the fly when implementing things.
> With "zero configuration" I mean bootstrapping, things CouchRacer must know to be able to work.
>
> - `http://127.0.0.1:5984/racer$` is the default URL which should fit 99% of the time.
> - `http://user:password@127.0.0.1:5984/racer$` will do in case you need to give credentials.  There is nothing special to it!
>
> That's all to know.  CouchRacer will tell if something breaks (like the database is not available)
> and will try to automatically recover when things are sorted out.  At least that is how I need it.

CouchDB replication is asynchronous.  There is some way to get reproducible queries in CouchDB, but they are slow.
Hence if you think about CouchDB and keeping information separated, things are not instant.

For example if you update some document in one busy WebService, it can take several seconds to show up on a different WebService which is attached through replication.

> CouchRacer is fully asynchronous as well.  There even is no idea of synchronicity or reproducible sequence in which work is done.
>
> The only important thing is that the result, when everything stabilizes, is the same.  So order is only kept where order is important.
>
> This also means, that all functions must be predictable, idempotent and stateless.  This means same input, same output.
>
> Think of a function `f(a,b)` which combines some data and outputs some data.  `a` is the original value and `a1` is the next update of it.
>
> - Sequence A: `f(a,b)` | `f(a,b1)` | `f(a1,b1)`
> - Sequence B: `f(a,b)` | `f(a1,b)` | `f(a1,b1)`
>
> In both sequences, the `f(a1,b1)` must have the same outcome.  That is, `f` is stateless.
> If `f` isn't stateless (like outputting some `$RANDOM`), then we have a problem for sure.
>
> In that case you need to input a 3rd artificial piece of information, like:
>
> - `f(a,b,rnd)`: This is the beginning, where `rnd` is currently empty (because the database is not filled)
> - `f(a1,b,rnd)`: `a1` is updated.  `f` now determines it needs some random and populates `rnd` for itself.  So it gets called again:
> - `f(a1,b,rnd1)`: Now `f` must detect somehow (via signature of `a1`) that `rnd1` need not to be updated again and the output stabilizes
> - `f(a1,b1,rnd1)`: Now `b1` is updated.  Again, `f` needs another `rnd` and alters the table appropriately
> - `f(a1,b1,rnd2)`: This then is the final (stable) result of `f`
>
> When it comes to replay, following sequences (and many more) may show up:
>
> - `f(a,b,rnd)` | `f(a,b,rnd1)` | `f(a,b,rnd2)` | `f(a1,b,rnd2)` | `f(a1,b1,rnd2)`:  First the `rnd` is updated, then the rest
> - `f(a,b,rnd)` | `f(a1,b,rnd)` | `f(a1,b1,rnd)` | `f(a1,b1,rnd1)` | `f(a1,b1,rnd2)`: First everything else is update, then the rest
> - `f(a,b,rnd)` | `f(a1,b1,rnd2)`:  Here the start value jumps to the last value.  Everything which is intermediate can be skipped.
> - `f(a1,b1,rnd2)`: Here just the last values are provided, intermediates are skipped.
>
> Currently I have no good idea how to make it easy for functions to know when to create such `rnd` and when not.
>
> There is no way that `f(..,rnd2)` is followed by `f(..,rnd1)`, so within a field (parameter) the sequence is kept.
>
> Note that, due to some inter updates, some calculated fields (those coming from views) might have unpredictable and unexpected
> values before things stabilize.  Perhaps the most easy thing will be to just call `f` with the latest values alone.
>
> However CouchRacer has no way to control, how the functions in views are called.  And it is not completely clear yet,
> how CouchRacer will call JavaScript functions in CouchDB.  AFAICS this will need some dummy calculation tables
> which have design-docs with the needed functions, which then prepare the output using `emit` with a key and a value.
>
> (Perhaps these Dummies can be on some Dummy-CouchDB-Instances which just run in-memory.  CouchRacer could prepare them on the fly,
> all you need is to provide such calculation-only Dummy-Instances.)
>
> CouchRacer then creates Dummy-Docs, which trigger the recalculation.  Afterwards CouchRacer picks up the result (based on the keys)
> and than can create more Dummy-Docs from then while deleting the old intermediate documents.  Probably.
