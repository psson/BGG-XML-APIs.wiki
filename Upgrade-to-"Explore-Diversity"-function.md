The current function works but just grabs all unique games and expansions and outputs BGG forum code with one section for games and one section for expansions.

# Needed improvements
* Order games by date played
* Output date of first play
# Pseudocode 
Requires sorted XML of all plays of the time period.

Run through XML

For each play

Add Game ID to dictionary with date, ignoring exceptions from duplicate keys.

Same for boardgame expansions but different dictionary.

For each dictionary, output forum code with date.
