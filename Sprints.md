## Table of Contents
1. [Sprint 1](#sprint-1)
    1. [Initial Project Definition](#initial-project-definition)
    1. [Architecture Decision](#architecture-decision)
    1. [Final Project Definition](#final-project-definition)
    1. [Base Project Creation](#base-project-creation)
1. [Sprint 2](#sprint-2)
    1. [Requirements Meeting](#requirements-meeting)
    1. [User Interface Demos](#user-interface-demos)
    1. [Deliver Software Version 1.0](#version-1.0-details)

## Sprint 1
### Initial Project Definition
We sent our initial project definition to Liam Peyton for review. Here are the comments we received:  
* Actors and Use Cases
  * A short single sentence description of each actor and use case would help
  * Most of the task use cases that are in common could be put into a single use case called Manage Task
  * Missing admin use case: Manage/View List of instructors and possibly Create/Remove Instructor
  * Missing a DB actor
* Architecture
  * Lacks specifics and a description
* Impact assessment
  * Should be more specific and precise for the project. 
  * Financial costs include how much it will cost to host the system when deployed and availability/cost of resources needed to maintain it.

### Architecture Decision
The two groups met with Liam Peyton and Frank Bouchard in order to decide the type of architecture to be used for the project. It was decided to use **NodeJS** for the Web service and **PostgreSQL** for the database. For security reasons, the SQL queries will either be placed as stored procedures in the database, or be contained in a single .js file on the server.

### Final Project Definition
Based off of the comments received by Liam and the meeting held for the architecture decision, the final project definition was submitted.

### Base Project Creation
A base project was created including a **NodeJS** server and a **ReactJS** client. The application runs both on a dev client server and on a Node server. Click [here](https://github.com/merekorlowski/engineering-outreach/wiki/Development-Environment) to view the development environment, which includes instructions on installation and running the application. 

## Sprint 2

This sprint is a 3 week sprint scheduled to run from February 12 - March 2nd.
At the end of this sprint the three items listed below are to be completed and in particular version 1 of the software will be delivered

### Requirements Meeting
Meeting to discuss functional and non functional requirements

### User Interface Demos
Meeting with customer to show Mockups 

### Deliver Software Version 1.0
Software version 1.0 will be a skeletal system with very limited functionality .
Functionality to de defined *