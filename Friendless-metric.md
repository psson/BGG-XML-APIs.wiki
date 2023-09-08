# Description
The Friendless metric looks to find if your game collection is being played by counting unplayed games. Because gamers tend to accumulate games from others that may not be the most interesting, you're forgiven one of your least played games for each of your games played 10 times or more.

# Algorithm
Sort a list of your game collection by number of plays
Count the number of games played 10+ times
Starting in the least played end of the list, move past one game for each game played 10+ times
When done, if the number of plays is a positive number, this is your Friendless metric
If it's a zero, count the remaining zeroes and multiply by -1 to find your Friendless Metric

# Status
Done and tested