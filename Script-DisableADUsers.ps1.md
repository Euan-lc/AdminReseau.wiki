# What
The disable users script will disable all users specified in the input csv file.

# Why
The script is a more time efficient way of disabling a large number of users.

# How
## Running the script
To run the script open a command prompt while logged on to an account with administrative privileges in the domain in which you wish to add the new users. Navigate to the directory with the scripts (On the DC this is under C:/Scripts), then type in the command `./DisableADUsers.ps1 -path [path/to/input.csv] [-delimiter [the delimiter used in the csv. default is ';']]`. The two parameters are: path ; delimiter. _path_ is the path to the csv file containing the users to be disabled. _delimiter_ is the delimiter used in the csv file which by default is ';'.

## Input file
|samAccountName|
|-|
|Euan|