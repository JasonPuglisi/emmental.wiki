## [1] What is the URL of your Github project?

https://github.com/JasonPuglisi/emmental

## [2] How did you breakup your projects and what are the security ramifications?

We are breaking up the project into seven sections: application setup and hosting, site designs, site authentication, SQL injections, SSRF vulnerabilities, and command injection vulnerabilities. The first section outlines who our team is going to stand up the project. It covers setting up a centralized repository to host and track the development of our project as well as the issues we have assigned to group members. After successfully outlining the issues, deadlines, and setup of the project, we will start creating mock ups and designs for the web application. Then after we have agreed upon designs and mock-ups for the project, we can begin to write the authentication portion of the application. After authentication is successfully incorporated, we can begin to write page content, add the video upload feature, and host it behind the site authentication. With all of these components up and running, we can begin to introduce vulnerabilities into the application. First, the team will incorporate SQL injection vulnerabilities into the application. Then, after successfully incorporating those vulnerabilities, we will add Server Side Request Forgery (SSRF) type vulnerabilities. Finally, to wrap up the project, we will add in command injection type vulnerabilities.

## [3] How did you choose to break down your Epic into various issues (tasks)?

Our epic is broken down into sprints. Each sprint consists of a set of issues that the team is working to solve. Project issues will range from core functionality requirements to specific vulnerabilities to be added into the web application. Depending on the complexity of a task, it may be that a sprint contains one or more issues per team member. The amount of tasks assigned during a sprint will be based on the time and work complexity of the overall sprint as well as the requirements of the individual tasks. We hope to equalize the workload between all of the sprints as much as possible.

# [4] How long did you assign each sprint to be?

Each sprint will range from one to two weeks depending on the amount of work required for the sprint. Most sprints we believe will take about a week to complete, but there are a few that we anticipate will need two weeks. For example, some of the testing and vulnerabilities needed in the application may take two weeks to develop and test.

## [5] Did you deviate from the Agile methodology at all? If yes, what is your reasoning for this?

Overall, we are following the Agile methodology as closely as possible. We have set times for sprints, meetings at the conclusion of each sprint, and we have a test driven development cycle. One exception to the Agile methodology that our group meetings are less frequent. We plan to have our meetings at the beginning and end of each sprint instead of daily stand ups. We are doing this so we can plan out the work for each sprint and at the end review and plan for the following sprint.

## [6] How do you ensure that after each issue/milestone that security has been verified? How would you identify such issues in an ideal environment?
First, we are developing comprehensive unit tests for each addition or modification to the codebase. Travis CI will ensure that all of these tests are passing before new changes are merged into the master branch. he GitHub repository is set up so that changes cannot be pushed directly to master, and must be submitted as pull requests instead. Pull requests must be reviewed and approved by at least one contributor besides the author before they can be merged. Finally, only a contributor can merge a change. These controls ensure that malicious or breaking code is not introduced into the repository, and trusted contributors have the final say for any change that goes through (assuming all tests pass).
 At times, contributors may perform manual testing on the application to ensure that unit tests are reporting results correctly and nothing is overlooked. Some unit tests will check core functionality while others will check for input sanitization. The more testing and peer review we have in our codebase, the better we can verify the security of our application at each sprint, milestone, and after each issue.

## [7] What Web Application security mechanisms are involved in your topology? What security mechanisms would ideally be involved?

## [8] What testing framework did you choose and why?