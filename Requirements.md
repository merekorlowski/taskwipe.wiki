## 1 Functional
**1.1** The system shall grant access to users with a valid username and password.  
**1.2** The system shall deny access to users with an invalid username and password.  
**1.3** The system shall allow a user to create a project by specifying a id, title and description.  
**1.4** The system shall allow a user to create a task by specifying a id,  title, a priority level, assignee and an associated project.  
**1.5** The system shall allow a user to modify a task.  
**1.6** The system shall allow a user to mark a task as complete.  
**1.7** The system shall allow a user to enter a time log to a task.  
**1.8** The system shall allow a user to view a weekly calendar of time spent on tasks.  
**1.9** The system shall allow a user to add a deadline to a task.  
**1.10** The system shall allow a user to add comments to a task.  
**1.11** The system shall, upon request, display all of the tasks assigned to a user.  
**1.12** The system shall allow a user to view their tasks as a list.  
**1.13** The system shall indicate which tasks have expired deadlines using a color code.  
**1.14** The system shall allow a user to sort tasks by their deadlines.  
**1.15** The system shall allow an administrator to assign a task to a user.  
**1.16** The system shall allow a user to modify a deadline to a task.  
**1.17** The system shall allow a user to delete a task.  


## 2 Non-functional
### 2.1 Performance
**2.1.1** The response time shall be under 10 seconds  * when data upload is involved e.g creating and storing of a task.  
**2.2.2** The response time shall be under 5 seconds *  when data download is involved e.g retrieving a task. 

### 2.2 Reliability and Availability
2.2.1 The system shall be available 98% of the time.

### 2.3 Usability
2.3.1 User interface shall be intuitive, effective and designed in line with Nielsen’s heuristics:  
2.3.1.1 The system shall keep users informed.  
2.3.1.2 The system shall use concepts and phrases familiar to users.  
2.3.1.3 The system shall support user changes (undo / redo / modifications).  
2.3.1.4 The system shall be consistent across views regarding phrases, icons and actions.  
2.3.1.5 The system interface shall be designed to prevent / minimize human error.  
2.3.1.6 The system shall be in line with recognition rather than recall.  
2.3.1.7 The system shall be flexible and efficient.  
2.3.1.8 The system shall only display relevant information.  
2.3.1.8 The system shall help users recognize and recover from error.  

### 2.4 Security
2.4.1 The system shall prevent unauthorized access to data.  
2.4.2 The system shall be accessed only through the University of Ottawa Virtual Private Network.  
2.4.3 The system shall allow user passwords to be stored in a hashed format.  
2.4.4 The system shall only accept passwords that contain both letters and numbers.  
2.4.5 The system shall only accept passwords with a minimum number of characters of 5 characters.  

### 2.5 Scalability
2.5.1 The system shall ensure load scalability when modifying, adding, or removing tasks, to accommodate changing load.  
2.5.2 The system shall allow minimal effort from users when adding new tasks or functionality.  

### 2.6 Data Integrity
2.6.1 The system shall present accurate and consistent data.  
2.6.2 The system shall ensure the validation of data inputs.  
2.6.3 The system shall ensure the storage of data as intended and upon later retrieval, ensure the data is the same as it was when it was originally recorded.

#### Design Point of View
From a design point of view, the performance of the system will be optimized by minimizing code complexity, and by ensuring the efficiency of SQL queries.
