+++
date = '2026-12-17T08:27:51-06:00'
draft = true
title = 'Quality'
+++
Quality Competency

# Competency Questions
- In what ways does your codebase exemplify engineering excellence? Be exhaustive as possible in your analysis.
Our codebase exempifys engrineering excellence through its decomposition of code into distinct organziational chunks, use of issues and pull requests, and effective use of comments and descriptive indicators. We also have 100% code coverage for the backend and database (97% for one component discussed in the testing infastructure competency post) that ensures that our code is running correctly. Our database is a MySQL server fully deployed and able to support multiple users. We also automate many processes such as testing through the use of a docker, mock databases (backend and database), vitest, and pytest. User studies were utilized to gather feedback on our project, the content of which we used to cater our design processes for components such as the QR code system, UI, and accessability features. We also conducted code reviews, with a set system where each person was assigned to code review for someone else to ensure code is correctly implemented and merges well with existing code.

- In what ways does it fall short? How would you addressed these issues if given more time?
Our codebase falls short in that we left out some accessability features, didn't use pull requrest for 100% of our pushes to main, and lacked some design considerations for the map view. If we had more time, we would work to improve the UI of the map view by adding more colors and color blind mode, go back and add more issues in the issue tracker, and implement an improved email login system that checks if the emails are valid grinnell emails (rather than just have @grinnell.edu in them).