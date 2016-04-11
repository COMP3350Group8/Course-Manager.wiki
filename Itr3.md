For this iteration, we had planned to do the following user stories:
* Grade Calculator: As a student, I'd like to be able to view my grades for each course. Cost: 1 week
The implementation of the Grade Calculator will require extending the Task class to handle the weight and score of tasks. The Tasks tables will have to be expanded to store these items.
The Grader class will handle calculating the Grade and remaining weight for each course.
* Reminders: As a student, I'd like to receive notifications to remind me to do certain tasks. Cost: 10 days
* Schedule: As a student, I'd like to view my current schedule. Cost: 1 week

In this iteration it was more important to thoroughly test the app UI, units, and run integration tests. Using Robotium we recorded testing on our program and were successful with the entire application. We also cleaned up code smells to make our code more appealing.

As a group, we finished the following user stories:
* Grade Calculator - extended the Task class to handle the weight and score of tasks
* Schedule - we were able to add the capability of adding the date and time of each course when added to the Course List. We were not able to add the calendar to view

Final Architecture:
![](http://s29.postimg.org/z9n1nhe2v/architectureitr3.jpg)