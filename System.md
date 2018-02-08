![](https://github.com/merekorlowski/engineering-outreach/blob/master/images/Screen%20Shot%202018-02-07%20at%208.34.21%20PM.png)

## ACTORS  

1. Employee : This represents a user who can be assigned tasks / workshops by an adminsitrator 

2. Administrator : This represents a user who is a program manager / coordinator and manages assignments.

Note : Database Access is strictly internal to the application so no external actors are required and any web service requests to the database will be initiated by either an Employee or Administrator 



## USE CASES 

Main Use Case 1 : Manage Task
***
This use case deals with activities related to task management

Sub Cases

a. View Task : This use case can be performed by an Employee and Administrator to view an existing task

b. Update Task Status : This use case is performed by an Employee to make changes to the status of the task s/he is assigned
 
c. Create task : This use case is performed by an Administrator to create a new task

d. Assign Task to Employee(s) : This use case is performed by an Administrator to assign an existing or new task to an employee 

e. Edit Task : This use case can be performed by an Administrator and Employee to modify an existing task or add more detail.

f. View Task Status : This use case can be performed by an Employee and Administrator to quickly view the status of a task.

***

Main Use Case 2 : Manage Employee
***
This use case deals with activities related to managing an employee 

Sub Cases

a. View Employee Calendar : This use case is executed by an Administrator to see an employee’s calendar which will include any tasks they’ve 
been assigned in that time frame and the status.

b. Create Employee : This use case is executed by an Administrator to create and add a new employee to the system

c. Remove Employee : This use case is executed by an Administrator to remove an existing employee from the system 

d. View Employee List : This use case is executed by an Administrator to see a list of all employees

e. Change Employee Role : This use case is executed by an Administrator to change an Employee to Administrator or vice versa 