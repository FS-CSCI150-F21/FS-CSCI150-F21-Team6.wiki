_The Pomodoro technique is a productivity technique used to break up focused work into timed intervals. 
<br /> Pomo Kingdom aims to reward these focused intervals with commonly found RPG game elements._
## Introduction 
### Purpose:
Pomo Kingdom is a timer that combines the Pomodoro technique with RPG elements to make focused learning more fun and interactive. The purpose of this wiki is to function as information documentation of requirements in the development of Pomo Kingdom. The requirements later described in the wiki help create priorities and act as milestones during the development of the software.
### Scope:
### Definitions:

List of Key Features:

* Pomodoro Timer with the ability to change the time for intervals.
* Account login that saves your progress
* Gain experience and level up as you use the app more. Gain Achievements/Items for reaching different levels
* Database that stores all of this data(account info, items gained, etc.)
* Having the front-end as both a web app and an android app


##  Description

### 2.1 Components:
The three main components of this project are the database, the web application client, and the android application client. Both the web and android apps will connect to the same database. The web and android apps will be very similar in design, just built for each platform.

### 2.2 Database:
We will be creating this database using MongoDB. The database is what will store the user’s information. This includes the user’s username and password, preferred settings, items and achievements received, the user’s current experience level, and other statistics as we see fit. Because it stores this information, it will also be used for the user to authenticate themselves when they log in with their username and password.

### 2.3 Clients(Web and Android app):
The clients will be the website that we create and the android app. Both of these applications will connect to the database. Once the user is logged in, the client will retrieve their data from the database and then let the user use different features of the app. The client can update the user’s information based on events in the client and can then send this updated information to the database. The differences between the web and android clients are only from the differences of the platform and adapting the client’s UX to match.

## Requirements
### UI: 
* User Registration Page
* User Login Page
* Main Page with Timer
* Settings Page
* Character Stats Page
* Items/Achievements Page
### Functional:
* Database
* User Registration
* User Login
* Pomo Timer
* User level-up/experience system
* Items/Achievements
* User Avatar
* Friend System
## Technology
### Android App:
Kotlin <br />
Android Studio
### Web App:
React <br />
Javascript<br />
CSS <br />
HTML<br />
### Backend:
PHP?<br />
MongoDB?<br />
Express/Node?<br />


