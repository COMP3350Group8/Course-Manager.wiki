The plan for this iteration was to finish implementing the ability to store course information on the application. Additionally, we planned to implement an SQLite Database to supersede the stub database used in the first iteration, add a task list and functionality, implement user accounts for privacy, and implement the ability for users to calculate their grades and track their progress. Furthermore, we have continued unit testing the application, and are attempting to add some integration tests as well.

The big user stories for this iteration are as follows:

1. Create Profile – I’d like to be able to create and access my own profile

   Priority: high
    
   Cost: 5 days

   David

2. Course information – I’d like to be able to add different types of course information to my courses

   Priority: high

   Cost: 3 days

   Yusuf

3. Add tasks – I’d like to be able to add tasks such as assignments to courses

   Priority: medium

   Cost: 4 days

   Anthony

4. Grade calculation – I’d like to be able to calculate my grades

   Priority: low

   Cost: 2 days

   David

We (Ian & Graham) are also working on testing and implementing the SQLite database and doing a dependency injection on the stub database.

  Priority: high

  Cost: 2 weeks

Many of the major changes in the source code reflect the additions of these user stories. For example adding a task list required an additional activity and class to function. Additionally the stub was made into a subclass of the SQLite database for easier testing of the system.

The behavior of the system has remained largely unchanged with the exception of the ability to store data on the application that remains after shutting down the system and the addition of more user stories.

There was a small issue where we ended up having to work in two different branches on Sunday as we were finishing up the iteration. 