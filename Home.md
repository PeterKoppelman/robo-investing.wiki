Welcome to the robo-investing wiki!

This project will create a sample securities portfolio given specific data entry items. The securities will be limited to ETFs and mutual funds.

The MVP for the project will be a portfolio made up of a maximum of 5 -6 mutual funds and ETFs. The target audience for the project is someone that is investing in the financial markets for the first time. It is envisioned that the client will have a maximum of $100,000 to invest.

The weighting of the portfolio will be made on a combination of age and risk tolerance. As a person gets older the 'risk neutral' point for determining the weighting of the portfolio will become more conservative.

The directory structure of the system is as follows:

prod

  |->apps

  |->database

  |->create_table

The main directory contains a single program called apps.py. The apps program runs the system. It contains the main screen and calls the callback and layout programs.

The apps directory contains the following programs"

1) callbacks.py - contains all of the callbacks for the system. It has four sections:

    a) login

    b) open_account

    c) sample portfolio

    d) contact

2) layout.py - this contains all of the html and css logic.

3) reference.py - this program contains all of the reference data and parts of the database calls. It contains some information that is private to the company such as the id and password for the email that we are send information from and the id for the database call to Investors Fastrack.

4) scheduler.py - this is a scheduler program that runs at 6:45 pm Monday - Friday to get market data for the current day from Investors Fastrack

The create_table directory contains one program called create_table. This creates all of the database tables and gets all of the historical data for the prices tables. The database is in the database directory.
