This is a scouting webapp intended for gathering data on robots participating in a specific FRC competition.

Goals: 
- efficiency: optimized memory usage, only gathering neccesary data
- data integrity - only reporting correct data

Ways we implement these goals:
- giving scouters as little to do as possible
-- if scouters are confused or low on time, they may forget to enter data or enter incorrect data
-- the UI should be readable at a glance -> uses symbols instead of words whenever applicable
-- data that is not important to scouting captains should be omitted
-- keep relevant data on one page
