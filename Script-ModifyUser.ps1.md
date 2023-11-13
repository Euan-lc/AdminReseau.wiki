# What
How to use the ModifyUser.ps1 script

# Why
Manually modifying Active Directory users one by one is slow and inefficient. This script lets you automatically modify a large number of AD users.  This is useful for large changes in personnel or access. When modifying a sector or group.

# How
## Running the script

To run the script open a command prompt while logged on to an account with administrative privileges in the domain in which you wish to add the new users. Navigate to the directory with the scripts (On the DC this is under C:/Scripts), then type in the command `./ModifyUser.ps1 -path [path/to/input.csv] [-delimiter [the delimiter used in the csv. default is ';']]`. The three parameters are: path ; delimiter. path is the path to the csv file containing the users to be created.  delimiter is the delimiter used in the csv file which by default is ';'.

## Input file format
The input file should be a csv file (comma separated value). It's contents should be conform to the following: 

UserName|FirstName|LastName|OU|SecurityGroup
-|-|-|-|-
Euan|Euan|Cockburn|utilisateurs|etudiants