# What is the URL of your Github project?

https://github.com/JasonPuglisi/emmental

# How did you breakup your projects and what are the security ramifications?

We are breaking up the project into seven sections. We are starting by setting up the project on Github/Travis CI and laying out the documentation mechanisms needed for the project. Then we will start creating mock ups and designs for the web application. Next, we will begin developing authentication for the application. Afterwards, we will start writing page content for uploading videos behind the authentication page. Then we will incorporate SQL injection type vulnerabilities into the application. After successfully incorporating SQL injection type vulnerabilities, we will add Server Side Request Forgery (SSRF) type vulnerabilities, and finally we will add in command injection type vulnerabilities.

Our application will hopefully only include the vulnerabilities we have explicitly included. Our goal is for the web application to have protections against other known types of vulnerabilities outside of the ones we are working to include. 

# How did you choose to break down your Epic into various issues (tasks)?

Our epic is broken down into sprints. Each sprint consists of a set of issues that the team is working to solve. Project issues will range from core functionality requirements to specific vulnerabilities that need to be added into our web application. Depending on the complexity and components of a task, it may be one or many issues to get a specific feature completed within a sprint. The amount of issues assigned to a sprint will be based on the time and work complexity of the overall sprint. We hope to equalize the workload in a sprint as much as possible.

# How long did you assign each sprint to be?

Between one and two weeks based on the amount of work required for each. Each sprint should take about a week apart from the authentication development and base feature development, which should take about two weeks.

# Did you deviate from the Agile methodology at all? If yes, what is your reasoning for this?

We are following the Agile methodology pretty straight on, the only thing that is being altered is that we plan to have our meetings at the beginning and end of each sprint instead of daily stand ups. We are doing this so we can plan out the work for each sprint and at the end review and plan for the following sprint.

# How do you ensure that after each issue/milestone that security has been verified? How would you identify such issues in an ideal environment?

We will develop comprehensive unit tests for each addition or modification to the codebase. Travis CI will ensure that all of these tests are passing before new changes can be merged into the master branch. At times, contributors may perform manual testing on the application to ensure that unit tests are reporting results correctly and nothing is overlooked.

The GitHub repository is set up so that changes cannot be pushed directly to master, and must be submitted as pull requests instead. Pull requests must be reviewed and approved by at least one contributor besides the author before they can be merged. Finally, only a contributor can merge a change. These controls ensure that malicious or breaking code is not introduced into the repository, and trusted contributors have the final say for any change that goes through (assuming all tests pass).