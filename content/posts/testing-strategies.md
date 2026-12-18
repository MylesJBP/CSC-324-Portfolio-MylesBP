+++
date = '2026-12-14T15:35:02-06:00'
draft = true
title = 'Testing Strategies'
+++
Testing Strategies Competency

# Competency Questions
- According to code coverage tools, what aspects of this component are covered with tests?
I was in charge of creating tests for the database. According to code coverage tools, all of the functions in the abstractQueries file are tested along with the constructor that creates a connection to a database (100% coverage). Such testing includes tests for the functions in abstractQueries: get_room, get_rooms, add_room, add_rooms, remove_room, add_building, get_buildings, update_status, add_user, and remove_user. There are multiple tests per function and all tests are completed using a teseting database that refreshes its variables between each test, ensuring consistent test conditions. the seed.py file also has tests, which is in charge of inserting and refreshing data in the databases. It has 97% coverage because it does not test the re-seeding for the main database because doing so would mess up main project data. Finally, prepare_for_backend file, which is utilized by the backend, has 100% coverage.

- What kinds of tests are they?
The database testing suite performs integration tests with a self-contained test database. They cover seed checks, normal behavior, edge cases, error handling, rollback, data consistency and SQL-injection safety. It also includes test to check data security, database migration, and expected failures.

- For code that is not covered by tests, why did you not cover them?
Code for migrate.py, schema.sql, queries.py, and rooms_list.py  are not tested because their purposes were to setup the SQLite and MySQL databases and therefore are not going to be re-used. They exist in the code-base for artifact purposes but do not need to be actively tested beecause they are not actively used by the program. seed.py only has 97% coverage because it does not test the re-seeding of the main database because doing so would reset the entire database setup for the project.

Link to Testing Files in Repository:
https://github.com/grinnell-csc324-fall-2026/room-reserve/tree/main/db/tests