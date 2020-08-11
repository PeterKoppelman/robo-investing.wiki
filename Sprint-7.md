### [[RB-700] [Continue to Work on System]](https://github.com/PeterKoppelman/robo-investing/projects/2#card-41927003)

Now that tasks to determine front end software and API request from vendor have been completed as a software engineer I want to create the following screens to complete the system:
1) Login screen for clients
2) Screen to show current and historical value of clients portfolio
3) FAQ screen
4) Screen for someone to create an account (become a client) and wire us money.

LOE: 25 hours

AC: The "Login," "Current/Historical", "FAQ," and "Wire" screens are functional.

### NOTES:

Review progress to date and get initial feedback from clients for backlog refinements. 
1) Determine feasibility of extra work that has been requested for release 1.0.
2) Re-prioritize work where necessary.
3) Correct estimates of time needed to complete tasks based on work done to date and knowledge obtained through that work.
4) Remove any tasks no longer deemed necessary.
5) Determine how we will get data from the vendor. Finalize strategy and code.
6) Create database for the following:
     a) Comments. We want to keep all of the comments that people send us in a database for future use.
     b) Daily close data for securities. This will also hold historical close data.
     c) Customer information.
7) Create design for the login and create an account screens.
8) Sketch out plan for historical performance of portfolio screen.

Get 'buy in' from product manager and clients for all changes that have to be made, the timing of the changes and whether they will be in release 1.0.

### [[RB-710] [Create Database Storage Mechanism]](https://github.com/PeterKoppelman/robo-investing/projects/2#card-41527933)

As a software engineer I want to create SQL queries to write securities data to a static database on an ongoing basis.

There will be multiple tables in the system:
1) Hold information on all comments.
2) Hold historical market close data on all securities in the portfolio.
3) Hold information on clients.

See [RB-620].  It is a critical path task for this task.

LOE: 10 hours

AC: Create the tables and incorporate them into the callback program for the screens where necessary. 

AC2: Test the code to make sure that it works. Add any information where necessary