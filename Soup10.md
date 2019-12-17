# What is _Soup10_?

Soup10 is a game for programmers. To play you must write an agent to interact with the game. The winner is the player who's agent survives the longest.

## How do I play?

Players submit their agent as a single-file script executable in a Linux environment. Entry is open to anybody.

The agent must provide a simple interface to be called from the host program. The main purpose of the agent is to respond to input describing its environment within the game with a list of moves it wishes to take. The script is added to the game and its performance is compared to the other agents over several runs. On each turn the agent is provided with information about its immediate environment and must respond with actions to take.

## The interface

The script must provide the following interface:
* <scriptname> [-a | --author]
  * Returns the name and email address of the player separated by a pipe, e.g.:
    * “**myplayer.py -a**” would return “**Joe Bloggs|bloggs@mmsi.com**”

* <scriptname> [-v | --version]
  * Returns the version number of the agent script, e.g.:
    * “**myplayer.py -v**” would return “**1.0**”

* <scriptname> [-m | --move] <data>
  * Returns a pipe-separated list of moves to be performed by the agent, e.g.:
    * “**myplayer.py -m ‘R015C027T2F0P0,R016C027T0F0P0, … R017C027T0F0P0’**” may return “**UL|UR**”

## The Environment

Data on the immediate environment surrounding the agent is provided when called with the **-m** or **–move** argument. The data will be a string describing the 25 squares surrounding the agent from the top left to the bottom right. Each square is comma separated, 10 characters long, and has the following format:

* Literal “**R**” coordinate specifier – the row number, starting from the **top** of the arena,
* Three-digit row coordinate,
* Literal “**C**” coordinate specifier – the column, starting from the **left** of the arena,
* Three-digit column coordinate,
* Literal “**T**” Type specifier – there are four types of squares, see below,
* Single-digit T value,
* Literal “**F**” Food specifier – the amount of food available in this square,
* Single-digit F value,
* Literal “**P**” Player flag – indicates that a predator (or another agent) is in this square,
* Single-digit P value

E.g.: .: if provided with the following input:

`“R768C446T0F0P0,R769C446T0F0P0,R770C446T0F0P0,R771C446T2F0P0,R772C446T0F0P0,R768C447T0F1P0,R769C447T0F0P0,R770C447T0F0P0,R771C447T0F0P0,R772C447T1F1P0,R768C448T2F0P0,R769C448T0F0P0,R770C448T2F0P1,R771C448T1F1P0,R772C448T0F0P0,R768C449T0F0P0,R769C449T3F0P0,R770C449T0F0P0,R771C449T0F0P0,R772C449T3F0P0,R768C450T0F0P0,R769C450T1F0P0,R770C450T1F0P0,R771C450T1F0P1,R772C450T1F2P0”,`

the player agent should interpret it as:

![Soup10_environment](https://user-images.githubusercontent.com/29670112/70954357-fe458500-20c0-11ea-822c-6706394267bf.PNG)

The agent is always in the center of the environment provided – in this example the agent is currently in a Water square.

## Moves

Each turn the agent may make two moves. Possible moves are:
* “**UL**” – move to the square to the upper left of the agent’s current position,
* “**U**” – move to the square immediately above the agent’s current position
* “**UR**” – move to the square to the upper right of the agent’s current position
* “**L**” – move to the square to the left of the agent’s current position
* “**R**” – move to the square to the right of the agent’s current position
* “**DL**” – move to the square to the lower left of the agent’s current position
* “**D**” – move to the square immediately below the agent’s current position
* “**DR**” – move to the square to the lower right of the agent’s current position
* “**EAT**” – eat food if available at the agent’s current position
* “**NOP**” – take no action

The agent must provide the intended moves as a pipe-separated pair, e.g.:
* “**UL|EAT**” – move to the upper left then eat the food in that square,
* “**R|DR**” – move to the square to the right, then move the square to the lower right of that square,
* “**DL|NOP**” – move the lower left then wait.

Agent moves are evaluated in parallel.
