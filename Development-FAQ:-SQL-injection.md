## 1. How would you fix your code so that these issues were no longer present?
First, we would disallow users from making direct SQL queries on the db. Before introducing this vulnerability, we had prepared SQL statements that prevented users from querying the db directly. Prepared statements help prevent the user from escaping strings or attempting to modify the sql query being made.

## 2. What are the limitations, if any that, of the SQL injection issues you've included?

Per our design, we limit a users ability to change, update, remove, or delete entries in the db. We didn't include the Python db function that would allow a user to make permanent changes. Another limitation is that are only able to make one query at a time. The multi query protection prevents users from making a chain of queries together. Lastly, the user is confined to queries made on the Emmental db.