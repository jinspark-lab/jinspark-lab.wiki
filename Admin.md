
# What is Admin Page?

Admin Page is maintenance tool for User's data.

As for "User", it means a user for this service which has "ADMIN" or "HOST" level in its account level.

GUEST user cannot access to admin page, and they can only see the "jinspark lab".


# Admin DB Access Strategy

### Option 1) Delete All + Insert All
 : Delete All data from table and put new data into table.

Pros>
- Easy to implement.
- Efficient Performance. (Only Deletion & Insert(Batch) queries are needed)

Cons>
- Difficult to track history. (Need to make additional system)

### Option 2) Delete only deleted + Upsert only changed
 : Delete only deleted element from table and put updated data into table.

Pros>
- Easy to track data changing history.
- Can keep fresh data on the table always.

Cons>
- Inefficient data query pattern (send many single queries for each edited/deleted items) => Not performant

### Option 3) SoftDelete
 : Set 'deletion' marker to the table and delete from batch process after.

Pros>
- Good at keeping history and reliable
- Efficient data query and easy to implement (Just doing upsert)

Cons>
- Data will be remained until certain time.
- Batch server/process is required to delete staled data.

For now, choose Option2 in that general data access pattern is not focused on heavy update/delete.
If someone has skills & careers, no need to delete usually. So Cons of option 2 maybe not be critical.

