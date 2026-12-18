+++
date = '2026-12-17T02:16:48-06:00'
draft = true
title = 'Infrastructure'
+++
Infrastructure Competency

# Competency Questions
- What development tools did you use through process to help write code and automate the build/deployment process?
To create the SQLite and MySQL databases, I wrote query files to allow the backend to interact with the database, and for abstract query files, I utilized the SQLAlchemy, pymysql, and sqlite3 libraries. For seed.py, argon2 is used to encrypt passwords along with dotenv. For testing, pytest was utilized to automate testing processes. Claude AI was used to help write tests and create a docker to run a local MySQL instance. Claude AI was also used to automate some editing on seed.py to help it accomodate the docker/expanded tests and implement the QR code system (front-end, back-end). Otherwise, official websites for MySQL and SQLite along with Youtube tutorials helped me setup the databases.

- What is one specific problem (e.g., debugging and issue) that you encountered while writing code and how did your tools help or hinder your ability to address that problem?
One problem that I encountered while writing code where my tools helped me to address the problem is when I was trying to migrate the project SQLite database into a MySQL server on my computer. SQLAlchemy was specifically very useful for allowing me to replicate the database. I utilized a Youtube tutorial to explain how to translate .sql file database code into python-written SQLAlechmy-compatable code that upon running inserted the necessary tables and data into my MySQL server. Creating a python file to perform the migration also created an effective template for others in my group to replicate the database if they desired to.