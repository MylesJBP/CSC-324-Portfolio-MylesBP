+++
date = '2026-12-17T08:50:40-06:00'
draft = true
title = 'Advanced Testing Tooling'
+++
Advanced Testing Tooling Competency

# Competency Questions
- What advanced testing tool or technology did you employ in your code?
I employed a testing harness to automate testing for the database part of our code.

- What did this tool/technology validate in your program?
This testing technology validated the database section of my program. By using a testing harness that includes a checker that runs either on a local install of MySQL or Docker instance of MySQL, developers are able to perform tests on the database without having to install MySQL themselves. Part of this harness is also a seed file that re-populates the testing database after each test is ran, ensuring that database information stays consistent across tests. Finally, pytest serves as the main testing library and automates running tests across different testing files. Together this testing harness creates a self-contained, automated testing environment for the MySQL database and associated queries that interact with it.

- How effective was it in this task?
It was completely effective in achieving its objective. Testing reveals that testing works whether the developer has MySQL installed and the testing database stays consistent acorss tests/runs.

- In what contexts did you envision yourself utilizing this tool/technology in the future?
Any instance where a database is being tested. The strategies utilized can easily be re-implemented for other database services/types and holds conceptual consistency in any instance where they are involved.

Link to Testing Files:
https://github.com/grinnell-csc324-fall-2026/room-reserve/tree/main/db/tests

Docker Setup:
https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/main/db/tests/test_test_setup.py