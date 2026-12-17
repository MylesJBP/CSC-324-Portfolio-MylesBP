+++
date = '2026-12-17T08:30:02-06:00'
draft = true
title = 'Domain Specific Achitecture'
+++
Domain Specific Architecture Advanced Competency

# Competency Questions
- Identify a portion of your codebase that you worked on that exemplifies domain-specific architecture. 
A portion of my codeback that exemplifies domain-specific architecture is the QR code system.

- What aspects of your software architecture arise because of the domain your program operates in or the technology it employs?
Aspects of my software architecture that arise because the domain the program operates in and the technology it employs are the ability to scan a QR code to reach a web-browser, input information without requiring a login, and set reservation of said page with that system. Specifically, zbar and qrcode libraries facilitate the creation of QR codes and ability for users to use them to navigate to the application. Because of the system being tied to the main app environmnt, the QR code system UI is meant to match the app with a red-white color scheme and drop-down menu for selecting how long the user wants to take a room for. Claude AI's usage allowed for easier implementation of said elements.

- What domain-specific/technology-specific problem does your architectural choices solve?
How does your solution solve these issues?
The domain-specific problem that my architectural choices solve are the need for users to reserve a room without needing to use the app/create an account. It also creates a physical means of app exposure. My architectural choices solve these problems by using QR codes that will be placed outside of academic rooms in the HSSC and Noyce to allow users to access the system without logging-in. Given that phonesc are a commonplace commodity on campus, such a system should be accessable for most intended users. Extensive planning for this architectural componnt can be found here:

QR Code System Planning:
https://docs.google.com/document/d/12oGfllKm4Z1xEgOL2-MARRWqpI-CVWSXubiVzznn9fc/edit?usp=sharing