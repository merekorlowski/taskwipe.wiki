#### View the related mockups for the scenarios [here](https://github.com/merekorlowski/taskwipe/wiki/Mockups). 
## 1 Login to the system

**Actor:** User  
**Precondition:** A user is logged in and on the Login Page  
**Functional Requirements Covered:** 1.1, 1.2  
**Non Functional Requirements Covered:** Security  
**Sequence:**  
1. The user presents their credentials to the system in the login form ("email", "password").  
2. The user clicks the "login" button.  
3. The system authenticates the user by verifying that the information matches what is in the database.  

**Test data:**
```json
 {
    "user": {
        "email": "morlo088@uottawa.ca",
        "password": "hashedpassword"
    }
}
```

**Postcondition:** The user is now logged in and is on the Tasks page of the application.  

**Alternative Sequence:**  
1. The user presents invalid credentials to the system in the login form ("email", "password"").  
2. The user clicks the "login" button.  

**Test data:**
```json
 {
    "user": {
        "email": "morlo088@uottawa.ca",
        "password": ""
    }
}
```

**Postcondition:** The system denies the user access and informs them that they have supplied invalid credentials.  

## 2 Creating a Task
**Actor:** User  
**Precondition:** A user is logged in and on the Tasks Page with an existing project already created.  
**Note:** If in the scenario an existing project has not been created, the user must first complete the sequence described in [Creating a Project](#creating-a-project) below.  

**Requirements Covered:** 1.3, 1.4, 1.5, 1.6  
**Sequence:**  
1. The user clicks on the "create task" button.  
2. The system displays a form for the user to fill with the following inputs: "title", "priority level" and "associated project".  
3. The user fills in the requested information.
4. The user clicks the "submit" button.  

**Test data:**  

```json
{
  "task": {
    "id": "t001",
    "title": "Develop Login Page",
    "priority_level": "High",
    "associated_project": "Capstone",
    "assignee": "Mark Joe",
    "deadline": "",
    "is_complete": "false"
  }
}
```

**PostCondition:** The task is now created.

**Alternative Sequence 1:**  
1. The user clicks the "create task" button.  
2. The system displays a form for the user to fill with the following inputs: "title", "priority level" and "associated project".  
3. The user does not fill out the form completely (i.e does not specify a title or priority level or associated project).  
4. The user clicks the "submit" button.  
5. The system informs the user of the missing field(s) and does not create the task.  

**Test data:**  

```json
{
  "task": {
    "id": "t001",
    "title": "",
    "priority_level": "High",
    "associated_project": "Capstone",
    "assignee": "Mark Joe",
    "deadline": "",
    "is_complete": "false"
  }
}
```

**Postcondition:** The user is presented with the form again.

**Alternative Sequence 2:**  
1. The user clicks the "create task" button.  
2. The system displays a form for the user to fill with the following inputs: "title", "priority level" and "associated project".  
3. The user clicks the "cancel" button attached to the form.  

**Postcondition:** The user is taken back to the Tasks page.  

### Creating a Project
**Actor:** User  
**Precondition:** The user is logged in and on the Projects Page.   
**Requirements Covered:** 1.3, 1.4    
**Sequence:**  
1. The user clicks the "create project" button.  
2. The system displays a form for the user to fill with the following inputs: "title", "description".  
3. The user fills in the requested information.  
4. The user clicks the "create" button attached to the form.  


**Test data:**  

```json
{
  "project": {
    "id": "p001",
    "title": "Capstone Project",
    "description": "Design a new version of the taskwipe system"
  }
}
```

**Postcondition:** The project is now created.  

**Alternative Sequence:**  
1. The user clicks the "create task" button.  
2. The system displays a form for the user to fill with the following inputs: "title", "description".  
3. The user does not completely fill out the requested information (i.e. does not specify a "title" or "description").  
4. The user clicks the "create" button.
5. The system informs the user of the missing field(s).  

**Test data:**  

```json
{
  "project": {
    "id": "p001",
    "title": "",
    "description": "Design a new version of the taskwipe system"
  }
}
```

**Postcondition:** The user is presented with the form to fill out.  

**Alternative Sequence 2:**  
1. The user clicks the "create project" button.  
2. The system displays a form for the user to fill with the following inputs: "title", "description".  
3. The user decides not to fill the form and clicks the "cancel" button attached to the form.  

**Postcondition:** The user is taken back to the Projects page.  

## 3 Managing a Task

### 3.1 Add Time Log
**Actor:** User  
**Precondition:** The user is logged in and on the tasks page.  
**Requirements Covered:** 1.10, 1.11  
**Sequence:**  
1. The user clicks on a task from the list.  
2. The system displays information about the task.  
3. The user clicks the "Add time log" button.  
4. The system opens a pop-up form with the fields "start time" and "end time".  
5. The user fills the form and clicks the "Add time log" button.  

**Test data:**  
```json
{
  "timeLog": {
    "startTime": "2018-03-08T11:00",
    "endTime": "2018-03-08T12:00"
  }
}
```

**Postcondition:** The time log list in the task contains a new time log.  

**Alternate sequence:**  
1. The user inputs an invalid "start time" or "end time".
2. The system displays an error message on the form.

**Test data:**  
```json
{
  "timeLog": {
    "startTime": "",
    "endTime": "2018-03-08T12:00"
  }
}
```

### 3.2 View Task Activity in Weekly Calendar
**Actor:** User  
**Precondition:** The user is logged in and on the tasks page and has at least 1 time log linked to a task.  
**Requirements Covered:** 1.12  
**Sequence:**  
1. The user clicks the activity navigation link.  
2. The system displays the different time logs for the current user's activity.  

### 3.3 Add comment to task
**Actor:** User  
**Precondition:** The user is logged in and on the tasks page and has at least 1 task.  
**Requirements Covered:** 1.14, 1.15  
**Sequence:**  
1. The user clicks on a task.  
2. The system expands the task displaying its properties.  
3. The user clicks the "Add comment"" button.  
4. The system displays a pop-up form with a text area.  
5. The user inputs a comment and clicks the "Add comment"" button.  

**Test data:**  

```json
{
  "comment": "More work to be done on this task."
}
```

**Post condition:** A new comment is added to the comments list of the task.  

**Alternate sequence:**  
1. The user clicks the "Add comment" button without inputting a comment.
2. The system displays an error message on the form.

**Test data:**  

```json
{
  "comment": ""
}
```