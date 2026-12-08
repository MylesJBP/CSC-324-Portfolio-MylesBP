+++
date = '2026-10-28T21:45:50-05:00'
draft = true
title = 'Self Learning Competency'
+++

Self-learning. Identify a portion of your tech tutorial that you developed.
- Describe the technology that the tutorial addresses and how it fits into your project.

The technology that the tutorial addresses is SQLite. SQLite is a database service that is localized (instead of server-based), meaning it entails creating a db on ones local computer that can be used/manipulated. It will be used for my group's project as the primary database for storing information for rooms, users, buildings, reservation informaiton, and prefered room information during development. It will likely be replaced with the server-based MySQL in the future. However, SQLite serves as an effective placeholder database system due to how quick and easy it is to setup compared to its alternatives.

- Evaluate how useful the tool was in your work. What were its strengths and weaknesses, especially in comparison with other tools you have used.

The tool was very useful in my work as a development database. An SQLite database is stored locally as a db file on an individual's computer, requiring minimal setup and configuration. This made it convenient for us to have a working database quickly which allowed us to start feature development within the first week of the project. Thus, some strengths are that SQLite requires minimal setup for use, that it is minimally taxing on our computers given that it is local rather than server-based, and that SQL (compared to other db options) has a defined structure (tables) that prevents repeated data and has high portablity. Some weaknesses is its lack of scalability and lack of cross-device support (given that the db is locally stored). We plan to eventually migreate to MySQL to address many of these disadvantages that will become more limiting as our project progresses.

- Identify one particular sticking point to using this technology that you would want your team to know about when adopting the tool and how you resolved it.

One sticking point to using this techology is the need to recognize how difficult it is to translate the code when using languages such as python. Doing so requires a bit of setup with SQLite extensions and the establishment of connections through a cursor object. Such a system complicates the simple usage of SQL langauge in one's code when integrating it with other parts of their project.