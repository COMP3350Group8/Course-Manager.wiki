The plan for this iteration was to finish implementing the ability to store course information on the application. Additionally, we planned to implement an SQLite Database to supersede the stub database used in the first iteration, add a task list and functionality, implement user accounts for privacy, and implement the ability for users to calculate their grades and track their progress. Furthermore, we have continued unit testing the application, and are attempting to add some integration tests as well.

The big user stories for this iteration are as follows:

1. Create Profile – I’d like to be able to create and access my own profile

   Priority: high
    
   Predicted Cost: 5 days

   Actual Cost: 7 days

   David

2. Course information – I’d like to be able to add different types of course information to my courses

   Priority: high

   Predicted Cost: 3 days

   Actual Cost: N/A

   Yusuf

3. Add tasks – I’d like to be able to add tasks such as assignments to courses

   Priority: medium

   Predicted Cost: 4 days

   Actual Cost: 6 days

   Anthony

4. Grade calculation – I’d like to be able to calculate my grades

   Priority: low

   Predicted Cost: 2 days

   Actual Cost: N/A

   David

We (Ian & Graham) are also working on testing and implementing the SQLite database and doing a dependency injection on the stub database.

  Priority: high

  Cost: 2 weeks

Many of the major changes in the source code reflect the additions of these user stories. For example adding a task list required an additional activity and class to function. Additionally the stub was made into a subclass of the SQLite database for easier testing of the system.

The behavior of the system was to remain largely unchanged with the exception of the ability to store data on the application that remains after shutting down the system and the addition of more user stories.

There was a small issue where we ended up having to work in two different branches on Sunday as we were finishing up the iteration. This led to a larger issue where much of the code was pushed to Develop before it was finished rather than a separate branch where it could have been finished. This has led to an application which doesn't work. Much of the code pushed to the repository was also pushed without any unit tests or modifying the integration tests. Also, there was a database class, forcing the package containing database code to be named Persistence rather than Database.

Another issue had to do with the database. Because we were only able to start running tests on its use in the application itself shortly before the deadline. We ran into a RunTimeException where the database was convinced a column (UserPassword) didn't exist, even though it did. After some research we decided the issue must be that the database version needs to be updated. We did not have time to implement this so we changed our code back to use the stub database.

For user stories, we were able to implement Create Profile, Add Tasks and we wrote code for our SQL database. We ran out of time for Grade Calculation and Course Information.

The app passes the SQLiteTest, but we were unable to implement the SQLDatabase for the app itself. It does run on the stub.

The database was made to work later in the evening