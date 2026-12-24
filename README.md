# Premier League Match Outcome and Scoreline Predictor

This is a Python and SQLite program that predicts Premier League match outcomes and scorelines using historical data. Built completely from scratch in pure Python—without external maths or data libraries like NumPy or Pandas - to implement all of the underlying statistical formulas manually.

# What it includes
1. SQLite database 
- When developing this, I wanted to use an API but they were either paid or had very small free calls avaliable, so I have used the database to store 6 seasons of historical match data from CSV datasets
2. Time Weightings 
- I use raw goal metrics for the league averages and home/away goals for/against averages and after weighting the different seasons' results I get 6 overall averages to use (home goals for/away average league wide, home team attack and defense strength, away team attack and defence strength) where the more recent seasons are weighed more heavily
3. Poisson Distribution and Monte Carlo Simulation
- After putting those numbers into a Poisson Distribution, using the expected goal probabilities from that the program runs 10,000 Monte Carlo simulations for any current season fixture the user picks, then will output a probability grid of outcomes and then the win/loss/draw percentage/tally and the top 3 most likely outcomes
4. Historical Testing and Data Leakage Prevention
- Since I chose to do an investigation into the program's accuracy for the NEA, I am testing it against historical fixtures in a separate developer environment script that is solely used for testing. When testing, the model only sees fixtures from before the fixture I choose for it to predict; filtering out the target match and all fixtures after means no future results leak into past predictions.

# Example Output
<img width="1323" height="600" alt="image" src="https://github.com/user-attachments/assets/6c9f859f-d39c-4594-91e7-e4775318f41e" />
<img width="1357" height="638" alt="750599446-bf149664-9fc7-4491-a535-c9acdfd92d82" src="https://github.com/user-attachments/assets/626fe0db-96b8-4458-84db-2f80c8649128" />
<img width="1352" height="174" alt="750601245-49615861-0069-4bb2-b424-f40b017e7262" src="https://github.com/user-attachments/assets/27c279fb-83f7-444d-b96a-921960e9095f" />

The first grid represents my Poisson distribution probabilities - to be used as weightings in the simulation
The second grid represents my weighted Monte Carlo simulation results. Seeing how the two grids have very similar probabilities acts as a validation to the simulation's logic

# Results of Historical Tests
**Tested between 2025/26 gameweeks 19-24 to reflect which will be tested in the current season. On top of that I have tested the final gameweek of 25/26 season to see how it works with a complete season of data
**----
# Project Structure
databaseMaker.py - creates sql tables and imports CSVs

sqlhandler.py - handles user inputs, OOP statistics calculations, Poisson Distribution and Monte Carlo simulations

databaseMakerDEV.py - creates sql tables and imports same CSVs as before but including an extra season so it can still go back 5 years for a test fixture from last season

sqlhandlerDEV.py - does the same as the other sqlhandler but allows me to access individual fixtures, it should work for a normal random game if not in testing mode but I don't intend to use it for that reason purely for testing

each season CSV - data to populate database
