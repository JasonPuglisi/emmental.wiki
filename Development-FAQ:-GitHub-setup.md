## 1. What is the URL of your Github project?

https://github.com/JasonPuglisi/emmental

## 2. How did you breakup your projects and what are the security ramifications?

We are breaking up the project into six sections: application setup and hosting, site designs, site authentication, SQL injections, SSRF vulnerabilities, and command injection vulnerabilities. The first section outlines how our team is going to stand up the project and where. It covers setting up a centralized repository to host and track the development of our project and how issues are going to be tasked in a sprint.

After successfully outlining the issues, deadlines, and successfully setting up the project, we will start creating mock up designs for the web application. Then after we have agreed on designs and mock-ups for the project, we can begin to write the authentication portion of the application. After authentication is successfully incorporated, we will write page content, add the video upload feature, and host it behind site authentication.

With all of these components up and running, we can begin to introduce vulnerabilities into the application. First, the team will incorporate SQL injection vulnerabilities into the application. Then we will add Server Side Request Forgery (SSRF) type vulnerabilities. Finally, to wrap up the project, we will add in command injection type vulnerabilities.

## 3. How did you choose to break down your Epic into various issues (tasks)?

We broke down the components needed for each of the six sections of the project into tasks or issues. Then we grouped up those issues with an overarching  feature or improvement that has been outlined for a section. Since the sections are sequential, as each section is completed, more of the web application is completed. Each new section is dependent on the work of the previous section.

To help achieve the goals and requirements of each section, we assign the work over the course of a sprint. Each sprint consists of a set of issues that the team is working complete. Depending on the complexity of a task, it may be that a sprint contains a few or many issues per team for that section. It will depend on the complexity of the feature needed for a particular section. We hope to equalize the workload between all of the sprints as much as possible.

## 4. How long did you assign each sprint to be?

Each sprint will range from one to two weeks depending on the amount of work required for a particular feature or function. Most sprints we believe will take about a week to complete, but there are a few that we anticipate will need two weeks. For example, some of the testing and vulnerabilities needed in the application may take two weeks to develop and test. For those cases, we have allocated a longer time period for those sprints.

## 5. Did you deviate from the Agile methodology at all? If yes, what is your reasoning for this?

Overall, we are following the Agile methodology as closely as possible. We have set time frames for our sprints, established regular meetings at the conclusion of each sprint, and we have a test driven development cycle. One notable deviation from the Agile methodology in our approach is that our group meetings are less frequent than a typical Agile methodology. We plan to have our meetings at the beginning/end of each sprint over the traditional daily stand ups. We are doing this so we can plan out the work for each sprint and have more work to discuss in each of our meetings.

## 6. How do you ensure that after each issue/milestone that security has been verified? How would you identify such issues in an ideal environment?

First, we are developing comprehensive unit tests for each addition or modification to the codebase. Travis CI will enforce this by checking all code blocks when a new pull request is made. This ensures that new changes are only merged after verification. The GitHub repository is set up so that changes cannot be pushed directly to master, and must be submitted as pull requests instead. Pull requests must be reviewed and approved by at least one contributor besides the author and run through a Travis CI test before they can be merged. Finally, only a contributor can merge a change. These controls ensure that malicious or error prone code is not introduced into the repository and that only trusted contributors can push code to the master branch.

At times, contributors may perform manual testing on the application to ensure that unit tests are reporting results correctly and nothing is overlooked. Some unit tests will check core functionality while others will check for input sanitization. The more testing and peer review we have in our codebase, the better we can verify the security of our application at each sprint, milestone, and after each completed  issue.