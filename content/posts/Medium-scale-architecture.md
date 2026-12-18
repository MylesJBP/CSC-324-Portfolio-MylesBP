+++
date = '2026-12-14T15:31:09-06:00'
draft = true
title = 'Medium Scale Architecture'
+++
Medium Scale Architecture Competency

# Competency Questions
- What architectural pattern does your program employ?
The architecture is deployed with 3 parts: frontend, backend, and database. The database only interacts directly with the backend, the backend with the databse and frontend, and the frontend with the backend. The database stores data and includes queries that allows the data to be manipulated based on the needs of the project. The database code connects to a MySQL server setup on my (Myles') computer.

- What components result from this pattern in your program?
Components that results from this pattern in my program include a functional MySQL database with multiple tables that interact with the backend. It also results in the front-end being able to pull from the backend such that inforamtion is correctly displayed and updated in the UI.

- What technologies and/or libraries make-up each of the components?
Technologies and/or libraries that make-up each of the components inclide:
database: pymysql (establish connection between server database and python code), MySQL (server database running on my computer), SQLite3 (before MySQL, local file-based database), pytest (for automated testing of the database code), conftest (for setting up tests using the docker), argon2 (for setting up encryption on information in database such as user passwords), SQLAlchemy (for migrating the SQLite database to MySQL using python).

backend: mainly Flask and adjascent libraries. Pytest for testing. Also uses argon2 for password encryption.

frontend: React and associated libraries. Vitest for automated testing.

Architectural diagram broken up by mutliple components (Medium Scale Architecture Tab):
https://docs.google.com/document/d/12oGfllKm4Z1xEgOL2-MARRWqpI-CVWSXubiVzznn9fc/edit?tab=t.5e18z73p53l0