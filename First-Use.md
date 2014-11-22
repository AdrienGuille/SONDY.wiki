## Requirements

- MySQL server
- 4GB RAM (min), 8GB RAM (recommended)
- Java SE 7 (as of now, SONDY isn't compatible with Java 8)

## Launching SONDY

A .bat script is provided for Windows users. Simply double-click it to launch SONDY.
A .sh script is provided for Linux and Mac OS X users. To launch SONDY, open a terminal, 
navigate to the directory where the script is and type «./autostart.sh».
Both scripts are text files that can be edited to adjust the amount of memory allocated to 
the application.

## Set up workspace and database

Go to "Edit -> Configure workspace" to set up the workspace. 
The workspace is a directory on your hard drive where SONDY stores data, imported 
algorithms and customized stop-word lists.
Go to "Edit -> Configure database" to set up the database.
The specified database user needs to have enough privileges to create tables and indexes.