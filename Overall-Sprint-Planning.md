# Overall Spring Planning

This course has 12 sessions. The first and last session are not sprint-based.

We have 10 sprints within which to work.

## Sprint 1

### LOE: 2 hours
[[RB-100] Determine Scope of Project](https://github.com/PeterKoppelman/robo-investing/projects/2#card-40219548)

### LOE: 2 hours
[[RB-110] Who is Our Client?](https://github.com/PeterKoppelman/robo-investing/projects/2#card-40219654)

### LOE: 2 hours
[[RB-120] Find Source Data](https://github.com/PeterKoppelman/robo-investing/projects/2#card-40219903)

## Sprint 2

### LOE: 5 hours
[[RB-200][Create Initial Cut of MVC Web Application]](https://github.com/PeterKoppelman/robo-investing/projects/2#card-40218511)

## Sprint 3

### LOE: 3 hours
[[RB-300] [Determine Logic]](https://github.com/PeterKoppelman/robo-investing/projects/2#card-39808092)

## Sprint 4

### LOE: 2 hours
[[RB-400][Determine Responsibility]](https://github.com/PeterKoppelman/robo-investing/projects/2#card-39627376)

## Sprint 5
### LOE: 2 hours
[[RB-500] [Determine Required Items from Data Provider] ](https://github.com/PeterKoppelman/robo-investing/projects/2#card-39627236)

## Sprint 6

Determine architecture to use for front end - will it be Dash or Dash Bootstrap Components? There seems to be an issue with Dash Bootstrap, but this maybe due to the software engineer's lack of knowledge as to how to use the product. Follow up with the instructor may be needed to make a final determination on the architecture to use.

Write code for front ends in Dash and Dash Bootstrap for use in initial review of code with clients (initial review will take place as part of Sprint 7).

Write code for download of closing data from Investors Fastrack.

Client information and market data will be held in an RDBMS, most likely sqlite or mysql. If time permits, the project team will look at using a cloud product to hold the data.

Initially Peter will handle the front end and Michael will work on the download of data from Investors Fastrack.

### LOE: 5 hours

[[RB-600] Determine Architecture to use for Front End](https://github.com/PeterKoppelman/robo-investing/projects/2#card-41526784)
Architecture for the front end will be Dash from Plotly and Dash bootstrap components from Faculty AI. The database will be sqlite (RDBMS). For the MVP there will not be a lot of data. If time permits, we will investigate using cloud software.

### LOE: 2 hours

[[RB-610] Start writing code to get market data](https://github.com/PeterKoppelman/robo-investing/projects/2#card-41526914)
As of July 15, we have successfully used the vendor API to get daily data. Exactly how we will use this in a production environment has yet to be determined. Should we pull down the data that we need every time we run the system or run a cron job every night to just pull down the information that we need in our database and have the system get data from the database when we need it.

### LOE: 3 hours
[[RB-620] Write cron job to automate download of market data every business day](https://github.com/PeterKoppelman/robo-investing/projects/2#card-41526997)

## Sprint 7

### LOE: 25 hours

[[RB-700] [Continue to work on system]](https://github.com/PeterKoppelman/robo-investing/projects/2#card-41927003)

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

Continue coding on project.

As a project manager 
I want to make sure that the workload that we have agreed upon with the client is feasible for MVP in the time frame that we have agreed to.

As a software engineer
I want to make sure that I can complete the work in the time given

As a web designer 
I want to make sure that I can complete the work in the time given.

## Sprint 8

### LOE: 15 hours
[[RB-800] Learn more about software](https://github.com/PeterKoppelman/robo-investing/projects/2#card-41927280)
Learn more about HTML and CSS so htat hte look and feel of the screens in the project look more professional.

### LOE: 5 hours
[[RB-810] Have first cut of remaining screens in the system ready for client review](https://github.com/PeterKoppelman/robo-investing/projects/2#card-41948264)

## Sprint 9

### LOE: 3-10 hours
[[RB-900] Feedback from clients of Initial System](https://github.com/PeterKoppelman/robo-investing/projects/2#card-40471197)

## Sprint 10
[[RB-1000] Demo of Final system](https://github.com/PeterKoppelman/robo-investing/projects/2#card-40470990)

LOE: 7 minutes.