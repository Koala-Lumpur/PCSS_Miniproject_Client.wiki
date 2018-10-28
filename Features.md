# A client has the following features:

* choosing a name (with the exclusion of empty value)
* selecting a class out of the 4 implemented classes (warrior, ranger, mage, assassin)
* selecting which team to join (out of the two teams)
* using a list of commands (help, stats, ready, showteam)
* connecting to a lobby with (max 4 client at a time)
* entering the first turn of a game after all four players are ready
* selecting a skill
* selecting a target out of the four connected clients

# Client features not implemented:

* combat
* dealing damage and sending the value to the server (Only works for the first three players)
* getting hit by another player and receiving this value from the server
* not being able to hit team members or yourself
* entering new turns until one of the two teams win
* disconnecting from the server
* Switching teams only works client-side

# Known issues:
* Switching teams does not send any information about this to the server

# Development issues:

The game was ultimately not finished due to a number of external factors; Due to extended sickness and following medical procedure, one of the group members was only available to work on the project for the final week before hand-in. Furthermore, two group members departed from the study in the final week. As these were both assigned to program on the server, workload had to be distributed less stringently, with people assigned to the client having to work on the server and vice versa. This impaired the development process quite heavily. This meant that the product overall did not fulfill our criteria and ended up not working as intended.