### User Story -> Task
Once a user story is established, it is converted into a task and assigned to a developer via the boards page in the repository. A task must include proper labels and be associated with a milestone.

### Task -> Coded/Tested
The task is then coded and tested using unit tests and integration tests. Also, the code must be commented using the JSDoc commenting format. **IMPORTANT:** Please merge your local branch with the latest code from the dev branch before testing the new code.

### Pull Request / Code Review
Once the code has been fully tested, a pull request is made and a developer is selected to perform the code review.

### Merge
Once the code has been fully reviewed, it is either accepted or declined. If accepted, the code is merged to the dev branch and the task is sent to the Done column in the board, otherwise it is reassigned to the developer.

### Inline Code Documentation
All code to be pushed must have a descriptive comment on what the class is about, at the beginning of each class file. Inline documentation should also be employed as well.  

**Note:** Each task should take no longer than 1 day in order to avoid collisions with the master branch.