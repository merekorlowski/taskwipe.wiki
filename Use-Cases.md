![](https://github.com/merekorlowski/taskwipe/blob/dev/resources/images/use_case_diagrams/use_case_diagram.png)
## ACTORS  

**1. Regular user (Employee):** This represents a user who can be assigned tasks/workshops by an administrator 

**2. Administrator(user with specific privileges):** This represents a user who is a program manager/coordinator and has the privileges to manage tasks or employees working on tasks and projects.

**Note:** Database Access is strictly internal to the application so no external actors are required and any web service requests to the database will be initiated by either an Employee or Administrator 

## USE CASES 

### 1 Manage Task
This use case deals with activities related to task management.

#### Sub Cases
**a. View Task:** This use case can be performed by an Employee and Administrator to view an existing task.  
**b. Update Task Status:** This use case is performed by an Employee to make changes to the status of the task s/he is assigned. An example of this would be adding a comment or modifying the deadline.  
**c. View Task Status:** This use case can be performed by an Employee and Administrator to quickly view the status of a task.  

***

### 2 Manage Task (Restricted to user privileges)
This use case deals with activities related to task management but restricted to user with privileges.  

#### Sub Cases

**a. Create task:** This use case is performed by an Administrator to create a new task.  
**b. Assign Task to Employee(s):** This use case is performed by an Administrator to assign an existing or new task to an employee.  
**c. Edit Task:** This use case can be performed by an Administrator to modify an existing task or add more detail.  
**d. Delete Task:** This use case can be performed by an Administrator to delete an existing task.  

***

## 3 Manage Employee
This use case deals with activities related to managing an employee.  

### Sub Cases
**a. View Employee Schedule/ Calender:** This use case is executed by an Administrator to see an employee’s calendar(Schedule) which will include any tasks they’ve been assigned in that time frame and the status.  
**b. Remove Employee from Task:** This use case is executed by an Administrator to remove an existing employee from a task.  
**c. View Employee List:** This use case is executed by an Administrator to see a list of all employees.  
**d. Change Employee Role:** This use case is executed by an Administrator to change an Employee to Administrator or vice versa.  

***

### 4 Manage Project
This use case deals with activities related to managing a project.  

#### Sub Cases
**a. Create Project:** This use case is performed by an employee or an Administrator to create a new project.  
**b. Add Task to Project:** This use case is performed by an employee or an Administrator to add a task to a project.  
**c. Edit Project:** This use case can be performed by an employee or Administrator to modify an existing project or add more detail.  
**d. Delete Project:** This use case can be performed by an employee or Administrator to delete an existing project.  

***

### 5 Manage Schedule
This use case deals with activities related to managing the Schedule/Calendar.  

#### Sub Cases
**a.View Schedule:** This use case can be performed by an Employee and Administrator and displays a calendar view of the schedules for all existing tasks.  
**b. Update Schedule:** This use case is performed by an Employee and Administrator to make changes to the schedule.  
