For this project it was required to use a SCRUM procedure, this meant that the project was split into different sprints where features would be implemented, these sprints lasted for three days each. The features being implemented during each sprint would be planned on the first day of every sprint.

First we produced a product backlog, which looks as follows:
* A startGame method should be created which allow a player to join the server lobby.
* The player should be able to select a name and class when connecting to the server.
* The name and class attribute should be sent to the server.
* The player should be able to select a team after connecting to the lobby.
* The player should be able to equip “x” number of items and/or spells before starting a game.
* Players should be able to fight against each other in a turn-based combat system.
* The computations (player interaction) done by the server should be sent back to the clients.
* The clients should display the whole process of the game (turns, attacks, choices of spells, health status).
* The players should be able to disconnect and leave the server.
* An enumerator should be used for getting most class information.
* Players should be notified when other players connect.
* The player should be able to switch teams at any time in the lobby.
* Commands for the client.


For planning the sprints a web application called ClickUp was used, where each sprint would be split up in a graphical interface that is easy to read. With this application you are able to tasks to each sprint where each task could be assigned a status, such as "Complete", "pending", "In progress" and "not working"

Sprint 1 - 15-17/10/2018
1. A startGame method should be created
2. The player should be able to enter a name when connecting to the server
3. If the name attribute is empty or its value is null, the player should be forced to input a valid name 
4. A method should check for invalid (empty) name entries
5. The name should be sent to the server
6. Various statistics and numbers 