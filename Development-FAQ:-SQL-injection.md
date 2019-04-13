## 1. How would you fix your code so that these issues were no longer present?
We would disallow users from making direct SQL queries on the db. Before introducing this vulnerability, we had prepared SQL statements that prevented users from querying the db directly. Prepared statements help prevent the user from escaping strings or attempting to modify the sql query being made.

## 2. What are the limitations, if any that, of the SQL injection issues you've included?

Per our design, we limit a users ability to change, update, remove, or delete entries in the db. We didn't include the save db function that would allow a user to make the permanent change we have described. Another limitation is that we have imposed, is that a user can only make one query at a time. The multi query protection prevents users from making a chain of queries together. Lastly, the user is confined to querying the Emmental db.