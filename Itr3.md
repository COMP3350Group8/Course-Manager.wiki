For this iteration, we had planned to do the following user stories:
* Grade Calculator: As a student, I'd like to be able to view my grades for each course. Cost: 1 week
The implementation of the Grade Calculator will require extending the Task class to handle the weight and score of tasks. The Tasks tables will have to be expanded to store these items.
The Grader class will handle calculating the Grade and remaining weight for each course.
* Reminders: As a student, I'd like to receive notifications to remind me to do certain tasks. Cost: 10 days
* Schedule: As a student, I'd like to view my current schedule. Cost: 1 week

The actual cost of the Grade Calculator was around a week, though it was expanded on for this iteration. The actual cost of the schedule was also about a week. The reminders user story was not completed during this iteration, as we had some difficulty with the device API.

In this iteration it was more important to thoroughly test the app UI, units, and run integration tests. Using Robotium we recorded testing on our program and were successful with the entire application. Unfortunately the user stories were all tested at once as Robotium only allows a small number of free uses for each person. 

We also cleaned up code smells to make our code more appealing. These refactors include the Strategy Pattern for ArrayList, Strategy Pattern for Grade Calculation, and Abstract Database layer. The Strategy Patern for ArrayLists involved creating a class to convert the ArrayLists returned by the database to a representative string array. The Strategy Pattern for Grade Calculation also involved creating a static class, this one calculated the grades for each task and course so that the controllers didn't have to. The Abstract Database Layer involved creating a Database interface to make it easier to switch between the stub and sqlite database so that the controllers didn't need to depend on the details of those two classes.

As a group, we finished the following user stories:
* Grade Calculator - extended the Task class to handle the weight and score of tasks
* Schedule - we were able to add the capability of adding the date and time of each course when added to the Course List. We were not able to add the calendar to view
* Refactoring

Final Architecture:
![](http://s29.postimg.org/z9n1nhe2v/architectureitr3.jpg)