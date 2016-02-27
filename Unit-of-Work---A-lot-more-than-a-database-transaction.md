I came upon the Unit of Work pattern quite a while ago. At that time, to me, it sounded like nothing more than a database transaction. Prior to ORMs, the idea of tracking changes to an entity so you could later generate INSERT, UPDATE and DELETE statements seemed like the ultimate conclusion of this pattern.

Back then, it was just easier to hit the database as you went through your business logic. There wasn't a decent library that could help you to detect changes. Furthermore, even if you could detect changes, there was no way to tell what order the resultant SQL should be run in. Consider the case where you create a parent and a child record as part of your logic. In order to prevent a foreign key constraint violation, you had to insert the parent record first. This is even more complex when you have to deal with self-referential tables and massive object graphs. So at this point, I doubt most people would have even bothered digging into this pattern any further. 

Hidden within this pattern was the idea that you could limit the scope of your transactions. Throughout the changes going on in your business logic, you really don't need to be locking your database with a transaction. Only when you were ready to execute your SQL did you really need to wrap them in a transaction.

I think this pattern has not received as much attention as it should, and the strong tie to a database is probably to blame. The database is usually just one actor that needs to be updated after your business logic is run. Typical business logic involves hitting APIs, sending emails and auditing. The idea of treating all of these updates as an atomic operation is just as important as a database transaction. If you only update your database and fail to update another system, your update only sorta half-happened.

Some tools, like MSMQ, can help to guarantee that all the operations play part of a single transaction. Here, transaction means more than just a database transaction and requires operating system support (in the case of MSMQ, the Distributed Transaction Coordinator). Most of the time, this level of guarantee isn't necessary and you can write code that looks like this:

    Start tracking entities
         Perform business logic
    Detect changes
    Start DB transaction
         Execute SQL
         Call APIs (maybe via Message Queue)
         Send emails (probably async)
    Commit DB transaction

This code will prevent partial updates "most of the time". Normally, if an error occurs, it happens while saving to the database. If you get past that point, you can take some assurance that you can safely send updates to other systems.

If you want to rollback the operation if one of the API calls fails, let it throw an exception -- the DB transaction will rollback. However, if one of these operations is not critical, swallowing the exception may be acceptable. Just remember that most API calls can't be "undone", so failing after one or two updates occurs could spell trouble. If you require a series of updates to succeed or fail as a unit, a transactional message queuing solution may be required.

I should point out that any code happening within the transaction should be fairly quick. Tasks, like calling APIs and sending emails, are rather slow and might need to be performed asynchronously or after the transaction commits. Generally, if you are willing to swallow the exception, you can move it outside the transaction.

Of course, how do you know when an entity has changed? You would think a tool like Entity Framework would expose its internal change detection, but it doesn't. It does provide a method `DbEntityEntry<TEntity> entry = context.Entry(entity)` to get information about an entity's state. Also the `SaveChanges` method provides some details about entities it is saving. Neither of these are very usable.

I have resorted to writing my own library for detecting changes to entities. It's made using the Unit of Work pattern more feasible. I simply wrap my business logic with code to register (`Attach`) entities and then code to act on changes made to them. I still use EF and let it do its own change tracking, but I don't try to use it directly.