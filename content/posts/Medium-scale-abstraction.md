+++
date = '2026-12-14T15:16:48-06:00'
draft = true
title = 'Medium Scale Abstraction'
+++
Medium-scale Abstraction Competency

# Competency Questions
- What functionality does your code sample abstract away?
My abstractQuesries code abstracts away the choice of which MySQL databse the queries interact with to change the contents of said database. It utililizes and interface and object class to allow users to input MySQL databse conneciton information that will be stored in the class to establish a connection with the desired database.

- How does it mechanically achieve abstraction?
The code is formatted as a class that allows users to create an object by inputting MySQL databse connection information in the constructor (host, user, password, databasename) which will then establish a connection to and cursor for said database that is used in the class functions to manipulate informaiton within the databse. The functions assume the provided databse is setup with the tables/variables used for the room_reserve project. 

- What purpose does this abstraction serve in your larger program?
Thus, through this setup, the functions can interact with test databases without disrupting the primary database. It also prevents the need for connection information to be hard-coded as connection information is provided in the command-line when running the program. This ensures databse information security. By creating objects, other application that interact with the databse are able to easily organize their variables/objects such that they know what database is being manipulated using the queries.

Link to abstractQueries File in Repository:
https://github.com/grinnell-csc324-fall-2026/room-reserve/blob/main/db/src/abstractQueries.py