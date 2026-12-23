# Premier League Match Outcome and Scoreline Predictor

This is a Python and SQL (through SQLite module in python) statistical model that predicts Premier League match outcome and scoreline probabilities using historical data, Poisson distributions and Monte Carlo simulations. Due to it being for my NEA for my Computer Science A level, this has been made from scratch and not using any libraries like NumPy and Pandas.

# What it includes
1. SQLite database 
- When developing this, I wanted to use an API but they were either paid or had very small free calls avaliable, so I have used the database to store 6 seasons of historical match data from CSV datasets
2. Time Weightings 
- I use raw goal metrics for the league averages and home/away goals for/against averages and after weighting the different seasons' results I get 6 overall averages to use (home goals for/away average league wide, home team attack and defense strength, away team attack and defence strength) where the more recent seasons are weighed more heavily
3. Poisson Distribution and Monte Carlo Simulation
- After putting those numbers into a Poisson Distribution, using the expected goal probabilities from that the program runs 10,000 Monte Carlo simulations for any current season fixture the user picks, then will output a probability grid of outcomes and then the win/loss/draw percentage/tally and the top 3 most likely outcomes
4. Historical Testing and Data Leakage Prevention
- Since I chose to do an investigation into the program's accuracy for the NEA, I am testing it against historical fixtures in a separate developer environment script that is solely used for testing. I don't need to worry about this for the normal program since it is used for any random match the user chooses, whilst in testing I am choosing a specific game so that I can filter its match ID and not include any data from after and including that game

# Example Output
<img width="1352" height="174" alt="750601245-49615861-0069-4bb2-b424-f40b017e7262" src="https://github.com/user-attachments/assets/27c279fb-83f7-444d-b96a-921960e9095f" />
<img width="1357" height="638" alt="750599446-bf149664-9fc7-4491-a535-c9acdfd92d82" src="https://github.com/user-attachments/assets/626fe0db-96b8-4458-84db-2f80c8649128" />
<img width="1331" height="657" alt="750599082-eb40e354-32c4-41ae-b8bc-fc8ce1a9292f" src="https://github.com/user-attachments/assets/ede2d4d5-5611-4ef6-8389-f5b34e716331" />



# Project Structure
databaseMaker.py - creates sql tables and imports CSVs

sqlhandler.py - handles user inputs, OOP statistics calculations, Poisson Distribution and Monte Carlo simulations

databaseMakerDEV.py - creates sql tables and imports same CSVs as before but including an extra season so it can still go back 5 years for a test fixture from last season

sqlhandlerDEV.py - does the same as the other sqlhandler but allows me to access individual fixtures, it should work for a normal random game if not in testing mode but I don't intend to use it for that reason purely for testing

each season CSV - data to populate database
