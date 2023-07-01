The current function works but just grabs all unique games and expansions and outputs BGG forum code with one section for games and one section for expansions.

# Needed improvements
* Order games by date played - DONE
* Output date of first play - DONE
# Adding link to first play of year
Solution is probably adding the date and the play ID as a PS object to the dictionary.
* Done, altered the hashtable containing first plays to also include the play id.