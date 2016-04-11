Because of changes to the structure of the application we have elected to include the Grade Calculator, Reminders, and Schedule user stories in this implementation.
* Grade Calculator: As a student, I'd like to be able to view my grades for each course. Cost: 1 week
The implementation of the Grade Calculator will require extending the Task class to handle the weight and score of tasks. The Tasks tables will have to be expanded to store these items.
The Grader class will handle calculating the Grade and remaining weight for each course.
* Reminders: As a student, I'd like to receive notifications to remind me to do certain tasks. Cost: 10 days
* Schedule: As a student, I'd like to view my current schedule. Cost: 1 week

In this iteration it is more important to thoroughly test the app UI, units, and run integration tests.

Final Architecture:
![](http://s29.postimg.org/z9n1nhe2v/architectureitr3.jpg)