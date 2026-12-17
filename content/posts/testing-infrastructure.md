+++
date = '2026-12-17T02:01:41-06:00'
draft = true
title = 'Testing Infrastructure'
+++
Testing Infrastructure Competency

# Competency Questions
Testing infrastructure: 
- Identify relevant components from your development infrastructure (IDE, build, etc.) that you use to test your project. 
One piece of testing infastructure used to test the project is a docker that contains a self-contained MySQL database connection.

- How have you automated your tests so that they both take “1-click” to run and run automatically as part of build validation.
I have automated my tests so that they both take "1-click" to run and run automatically by using pytest and docker. Pytest identifies files with "test" in them, running them automatically upon calling pytest from the terminal. Setup using config files also ensures that the right files are searched for by telling pytest where to search. A docker is used to create a self-contained instance of MySQL if users do not have it running on their computer. By keeping the testing environment self-contained, a docker removes the need for users to install MySQL to run tests, making the process easier and self-automated. However, if the user has an instance of MySQL running on their computer, the tests will utilize their own instance to run the tests.

- Describe a specific occurrence in which your testing infrastructure saved you and/or your team work?
A specific instance where my testing infrastructure saved my work is when I was preparing for our project presentations the week before finals week. I had made some changes to my code and went to run my pytests on the database to ensure that my new code did not mess with existing code processes. Upon attempting to run my tests, I was met with errors stating that MySQL was not being ran on my computer, leading me to discover that my computer was running a local install of MySQL rather than the brew version. Thus, upon fixing the issue, I was able to confirm that MySQL was running correctly and our databases were retrived by re-running the tests.