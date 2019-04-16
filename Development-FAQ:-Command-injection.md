## 1. How would you fix your code so that this issue is no longer present?

Firstly, the search function should not query the filesystem directly. It should query the database using a parameterized query.

If querying the filesystem directly is necessary, the command should be executed as a list of arguments instead of just a shell string. In addition, the function should ensure user input contains only alphanumerics and hyphens, as those are the only characters present in video IDs. If the input contains any other characters, the query/command should not be executed.