# What
How to use the UnlockUser.ps1 script

# Why
Unlocking user accounts manually after multiple failed login attempts can be time-consuming. This script provides a quick and efficient way to unlock user accounts in bulk, enhancing security and minimizing disruptions for end-users.

# How
## Running the Script
To run the script, open a command prompt with administrative privileges. Navigate to the directory where the script is located, then type in the command `./UnlockUser.ps1 -path [path/to/input.csv] [-delimiter [the delimiter used in the csv. default is ';']]`. The two parameters are: path ; delimiter. path is the path to the csv file containing the users to be created.  delimiter is the delimiter used in the csv file which by default is ';'.

## Input file format

UserName|
-|
Euan|