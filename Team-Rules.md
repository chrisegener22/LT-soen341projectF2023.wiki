# Github rules:
* Never work on the ```main``` or ```dev``` branch, always branch off into your own branch
* Make sure to do descriptive and understandable commit titles and descriptions
* Clear and understandable code -> commentate in code for legibility and easy review

## Branches
```master```: Production-ready branch. Only develop can be merged to master.  
```dev```: Development branch. Can only be merged to using the PR model. Only tasks, user stories, and bug branches can be merged to develop.  
```TASK-#```: Task branches. If a task requires code development, create a branch for it. Named according to the Task number (from issues).  
```US-#```: User Story branches. Used to develop the project's new features. Named according to the User Story number (from issues).  
```BUG-#```:Bug fixing branches. Named according to the bug number (from issues).  

Always branch off of the dev branch instead of the master in order to pull all the new features that were merged into development but not master yet.

When you think your feature is fully ready, it is time to do a pull request to the ```dev``` branch from your feature branch.  
->Ensure you resolve all merge conflicts  
->Ask for a code review by 2 other team members  
->Ensure your commits are descriptive  

## Issues
Follow the issue naming convention, namely TYPE-# (where first digit is the sprint number and second is the issue number) Ex. ```US-3.4```
Add the correct labels for the issue (For type, front-end/back end tasks, and priority)

