The project is in need of configuration files. As an example, my current 10x10 code has the BGG game IDs hardcoded into a wrapper function

# Candidates for config files
* BGG username(s)?
* Lists of BGG Game IDs for 10x10 challenges
* Codes for microbadges used
* Codes for colors

# TODO comments in files
Started using TODO Tree

# Data format for config files
Format of config file is JSON
Needs documentation in the project

# Application of configs to functions
Should all functions have a parameter for the config file?
Should there be a function that helps functions extract data from the config file?

## Types of configs
Is there actually two kinds of stuff in the config file? The microbadge configs are not the same as the challenge configs. Challenge configs are "natural" parameters to the functions while the microbadges aren't?
Should the microbadge configs just be optional parameters with default values?

## Challenge update function
Created a function that takes a config file, lists the contained challenges in a GridView to allow the user to select one challenge.
This then runs the appropriate function and returns the corresponding forum code.