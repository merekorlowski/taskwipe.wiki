## 1 Functional
**1.1** The system shall grant access to users with a valid email and password.  
**1.2** The system shall deny access to users with an invalid email and password.  
**1.3** The system shall allow a user to create a project by specifying an id, a title and a description.  
**1.4** The system shall display an error message when a user attempts to create a project with invalid input.  
**1.5** The system shall allow a user to create a task by specifying an id, a title, a priority level, an assignee and an associated project.  
**1.6** The system shall display an error message when a user attempts to create a task with invalid input.  
**1.7** The system shall allow a user to modify a task.  
**1.8** The system shall display an error message when a user attempts to modify a task with invalid input.  
**1.9** The system shall allow a user to mark a task as complete.  
**1.10** The system shall allow a user to enter a time log to a task with a start time and an end time.  
**1.11** The system shall display an error message when a user attempts to enter a time log with invalid inputs.  
**1.12** The system shall allow a user to view a weekly calendar of time spent on tasks.  
**1.13** The system shall allow a user to add a deadline to a task.  
**1.14** The system shall allow a user to add comments to a task.  
**1.15** The system shall display an error message when a user attempts to enter an invalid comment.  
**1.16** The system shall allow a user to view all of the tasks assigned to them.  
**1.17** The system shall allow a user to view their tasks as a list.  
**1.18** The system shall indicate which tasks have expired deadlines using a color code.  
**1.19** The system shall allow a user to sort tasks by their deadlines.  
**1.20** The system shall allow an administrator to assign a task to a user.  
**1.21** The system shall allow a user to modify the deadline of a task.  
**1.22** The system shall allow a user to delete a task.  


## 2 Non-functional
### 2.1 Performance
**2.1.1** The system shall load 95% of requests in less than 3 seconds.  

### 2.2 Reliability and Availability
**2.2.1** The system shall be available 98% of the time.  
**2.2.2** The system shall revert to a previous commit when the it is down in production.  

### 2.3 Usability
**2.3.1** User interface shall be intuitive, effective and designed in line with Nielsen’s heuristics:  
**2.3.1.1** The system shall keep users informed.  
**2.3.1.2** The system shall use concepts and phrases familiar to users.  
**2.3.1.3** The system shall support user changes (undo / redo / modifications).  
**2.3.1.4** The system shall be consistent across views regarding phrases, icons and actions.  
**2.3.1.5** The system interface shall be designed to prevent / minimize human error.  
**2.3.1.6** The system shall be in line with recognition rather than recall.  
**2.3.1.7** The system shall be flexible and efficient.  
**2.3.1.8** The system shall only display relevant information.  
**2.3.1.8** The system shall help users recognize and recover from error.  
**2.3.2** The system shall allow a user to perform 80% of the tasks in 3 clicks or less.  

### 2.4 Security
**2.4.1** The system shall prevent unauthorized access to data.  
**2.4.2** The system shall be accessed only through the University of Ottawa Virtual Private Network (VPN).  
**2.4.3** The system shall allow user passwords to be stored in a hashed format.  
**2.4.4** The system shall only accept passwords that contain both letters and numbers.  
**2.4.5** The system shall only accept passwords with a minimum of 7 characters.  
**2.4.6** The system shall encrypt the communication between servers by using an HTTPS connection.   

### 2.5 Scalability
**2.5.1** The system shall ensure load scalability when modifying, adding, or removing tasks, to accommodate changing the load.  
**2.5.2** The system shall allow minimal effort from users when adding new tasks or functionality.  
**2.5.3** The system shall use a load balancer to create a new node when the load is too high.  

### 2.6 Data Integrity
**2.6.1** The system shall present accurate and consistent data.  
**2.6.2** The system shall ensure the validation of data inputs.  
**2.6.3** The system shall ensure the storage of data as intended.
**2.6.4** The system shall ensure the data is the same as it was originally recorded when retrieving it.

## 3 Design and Testing Point of View
### 3.1 Performance

#### 3.1.1 Design Point of View
From a design point of view, the performance of the system will be optimized by minimizing code complexity, and by ensuring the efficiency of SQL queries. We will also try to use as few components as possible in a given page, to reduce the the amount of data being loaded every time. The less data being loaded every time, the faster the page loads and the les processing power is needed. Our goal is to keep the interface simple to increase both usability and performance.

#### 3.1.2 Testing Point of View
The aim of this test is to ensure stability and responsiveness of the system with varying amount of load which in this case is defined by the number of active users and number of API requests in a specified time frame. To simulate this, we will be using a framework for testing known as Artillery. Artillery provides us with a load testing toolkit which we can use to exercise the various methods. The results will provide us with an analysis of the system with regards to stability and responsiveness. As an example , we can use Artillery to simulate 2 users simultaneously requesting their activity calendar and N users simultaneously requesting their activity calendar. By comparing the resulting time taken from these two scenarios we can determine how well the system performs under load.

**Note:** N in this case is this the maximum number of users the system is designed to simultaneously accommodate (roughly 100). 


### 3.2 Reliability and Availability
#### 3.2.1 Design Point of View
In order to ensure that the system is reliable, if ever there is a bug in production, the code will be reverted back to the previous Git commit. Also, for a pull request to be merged into master, the code must first pass all unit, integration, web flow and load tests.

#### 3.2.2 Testing Point of View
This requirement will be met by using load testing (in particular related to stress / yield point) and regression testing. In a stress test we continually increase the load applied to the system past the predetermined limit it was designed to handle. The point at which failure occurs is known as the yield point. Knowing the yield point allows us to determine how reliable the system is. We will also be carrying out regression testing to ensure that new features or modifications do not cause malfunction(s) in the existing software.

### 3.3 Usability
#### 3.3.1 Design Point of View
In order to ensure a good usability of the system, the interface of the application will be designed using Nielsen’s heuristics. Also, sequence diagrams will be designed in order to determine the correct sequence for a given task. This will reduce the number of clicks required to complete a given task. For this type of requirement in particular, we will need to be in constant communication with the customer in order to propose to them mockups of the potential future system and hear their feedback and apply it in the next iteration.

#### 3.3.2 Testing Point of View
For the purpose of usability testing, a scorecard system will be used. We will ask evaluators(these could be stakeholders or even friends / colleagues) to undergo the critical scenarios outlined above. Upon completion they will be given a score card comprising of the 10 heuristics principles as outlined above and an option to grade how well the system satisfies the principle. The lowest possible score will be 1 and the highest possible score will be 5. Feedback will be obtained for any principle for which the system scores less than a 4 and appropriate changes will be made. 

### 3.4 Security
#### 3.4.1 Design Point of View
In order to ensure security, user requests will be validated on both the client and the server side. Also, user passwords will be hashed before being sent to the server and the database. In the future, HTTPS will be used when communicating with the production server to protect the transmission of data.

#### 3.4.2 Testing Point of View
This is primarily concerned with ensuring that users presenting valid credentials are able to access the system and unauthorized access is strictly prohibited. To test this we will:  
    * have a user with valid credentials attempt to access the system  
    * have a user with invalid credentials attempt to access  

### 3.5 Scalability
#### 3.5.1 Design Point of View
In order to ensure that the system can scale when under too much load, a load balancer will be used to create a new node when the CPU becomes too high. Also, the same API endpoints will be called from the different types of clients (i.e. desktop, mobile). This will allow more flexibility when introducing new types of devices or when modifying how the APIs handle the requests. Another design principle to be used is modularity. This will reduce the amount of changes needed to the code when configuring the server to handle more users.

#### 3.5.2 Testing Point of View
We have decided to use the tool Artillery in order to test the scalability of the system. This tool is written in Node.js and allows the run of load tests on a system. The load tests scripts are written in YAML and the tool allows us to choose how many virtual users to simulate the tests. We can choose the number of virtual users to be assigned to different scenarios. The low load (small number of users) will ensure that the system functions as intended. The high load ensures the system can support many users using the system at the same time. We will be taking note of the change of performance in function of the user traffic.

### 3.6 Data Integrity
#### 3.6.1 Design Point of View
In order to ensure data integrity, all user input will be fully validated before being sent to the server. This will be handled by the pages controller. Once the data reaches the server, it will once again be validated to ensure that there is no corruption during communication. 

#### 3.6.2 Testing Point of View
The testing plan for this requirement is ensuring users input data corresponds to the retrieved data from the database at all times. Also, validation of data inputs to the system will be tested. Data values which will be stored in the database, will passed as a parameter to the test cases. The test cases will check for the correctness of these data by comparing the stored data with the passed parameters.
