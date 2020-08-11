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



Screens for the system:
The following screens for the project have been completed:

Welcome Screen:
![](https://github.com/PeterKoppelman/robo-investing/blob/July-13-update/Welcome-screen.jpeg)


Create a Sample Portfolio:
![](https://github.com/PeterKoppelman/robo-investing/blob/July-13-update/Sample-Portfolio.jpeg)


Contact Us:
![](https://github.com/PeterKoppelman/robo-investing/blob/July-13-update/contact-us-screen.jpeg)


The following screens still have to be built:

Log in screen for clients

![](https://github.com/PeterKoppelman/robo-investing/blob/July-13-update/Log%20In.png)


Have a new client create an id and password:

![](https://github.com/PeterKoppelman/robo-investing/blob/July-13-update/Create%20an%20id%20and%20password.png)


Portfolio results Screen:

![](https://github.com/PeterKoppelman/robo-investing/blob/July-13-update/Portfolio%20Results.png)


And an FAQ screen




LOE: 20 hours
