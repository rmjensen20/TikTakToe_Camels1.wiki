# Objective
Tic-Tac-Toe is a two-player game that involves a board made of 3x3 squares. The goal is to get three of the same symbols in a row; either horizontally, vertically, or diagonally. The players are trying to match their chosen symbol in a row before their opponent while at the same time trying to prevent them from winning. 

# How To Start The Game
The users will be prompted to enter their names and to pick a symbol, either "X" or "O". The program then automatically randomly selects a player to start. The board will then be shown along with an index of the available locations a player can choose from. To place their symbol, the user will be prompted to enter the index that represents the desired location. To complete this move the user will press enter. 

# User Input Assumptions
* There will be two players 
* The user will choose either X or O
* Players will choose a location-based on the index of the board
* Players are trying to get three symbols in a row
* Players are trying to prevent their opponent from getting three in a row
* Players will input any variation of either yes or no

# Explanation of Software Messages/Output/How To Read The Board
Instructions print to inform the players of the rules and how to properly play the game. The board is a 3x3 grid that is indexed as 1,2,3 across the top, 4,5,6 across in the middle, and 7,8,9 across at the bottom. A message appears that asks for the players' names. Shows an error message when names that are inputted by the players are the same. Followed by a message that informs them NOT to enter the same name and to try again. It then assigns the names to "Player 1" and "Player 2" then prints out their name with their assigned player number. It then shows a message that prompts the player to choose either X or O and assigns either symbol to the player that chose it. The program will then return the player's name and which symbol they chose for a second glance. If an option other than X or O is chosen an error message appears that states that it is not a valid option and prompts the user to choose X or O again. Before every turn, the index of the board is shown with every available space to make it easier for the players. If a position is chosen that is not from the index an error message will appear that informs the user that their choice was not a valid position and prompts them to try again. Likewise, if the position is already taken, a message appears informing the player that the spot has been taken already and asks them to choose an available position. After the location is finalized by the player a message appears that states the name of the player and where they placed their symbol. A gameboard is then shown with their symbol in its proper location. If there is a winner or the game ends in a tie, a message appears stating the outcome of the game and asks if they would like to play again or end the game. 

# What Is Allowed and Not Allowed for User Input
## Allowed
* Different names to enter
* Any variation of upper and lowercase for Yes or simply Y
* Any variation of upper and lowercase for No or simply N
* Upper or lowercase X
* Upper or lowercase O
* Number from 1-9 index
* Available space within that index
## Not Allowed
* More than two players
* Same names for players
* Any number other than 1-9
* Choosing a location that has already been taken
* Answering other than Yes/Y or No/N
* Picking a symbol other than X or O

# Sequence of Play and What to Expect
Players enter their names and the program randomly assigns the first player to go. Player 1 can choose between "X" and "O" and Player 2 gets assigned the leftover symbol. Player 1 then begins by marking any of the 3x3 squares with their chosen symbol. Player 2 then follows. The aim is to create a straight line; either horizontally, vertically, or diagonally with their symbol. Players must try to accomplish this before their opponent while at the same time preventing them from creating a straight line. 

# How to End the Game
* 3 possible outcomes - Player 1 wins, Player 2 wins, Tie game
* If Player 1 gets three in a row. Player 1 wins.
* If Player 2 gets three in a row. Player 2 wins
* If none of the players get three in a row and all spaces are filled, it ends in a tie. 
After any of the three possible solutions are reached a prompt will appear that asks if the players would like to play again. To end the game, players will have to respond to this prompt with any of the acceptable variations of No. 
* Game_log.log will automatically be generated once the game starts to play, and will be updated with all of the log statements as the game occurs
