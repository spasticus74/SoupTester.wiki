# What is _Soup10_?

Soup10 is a game for programmers. To play you must write an agent to interact with the game. The winner is the player who's agent survives the longest.

## How do I play?

Players submit their agent as a single-file script. Entry is open to anybody.

The agent must provide a simple interface to be called from the host program. The main purpose of the agent is to respond to input describing its environment within the game with a list of moves it wishes to take. The script is added to the game and its performance is compared to the other agents over several runs. On each turn the agent is provided with information about its immediate environment and must respond with actions to take.

## The Game Arena

The game takes place in a wilderness approximately 900 squares across by 900 squares tall. Each square has a position, ‘type’, and amount of food. Each agent begins the game at a randomly selected position near the center of the arena.

## Squares

There are five types of squares defined, representing different environments. Each type has different properties within the game.

The types are:
* 0 – “Grassland” – the agent takes no damage while in a Grassland square, slight chance of food
* 1 – “Forest” – the agent takes no damage while in a Forest square, higher chance of food
* 2 – “Water” – the agent takes significant damage while in a Water square, no chance of food
* 3 – “Desert” – the agent takes significant damage while in a Desert square, no chance of food
* 4 – “Lava” – the agent takes large damage while in a Laval square, no chance of food
* 9 – “UNKNOWN” – the agent is unable to observe the square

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

E.g.: if provided with the following input:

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

## Agents

Agents start the game in a randomly determined position near the center of the arena, with 20 health points. Health points are lost:
* Every turn due to hunger, unless they have eaten during the turn. Hunger costs 1 health point,
* spending time in hazardous squares (Water, Desert and Lava). Hazardous squares cost 5 (Water/Desert) or 15 (Lava) health points,
* in conflict with other agents or predators. Conflict damage is between 1-10 health points to the loser.

## The interface

The agent script must provide the following interface:
* <scriptname> [-a | --author]
  * Returns the name and email address of the player separated by a pipe, e.g.:
    * “**myplayer.py -a**” would return “**Joe Bloggs|bloggs@mmsi.com**”

* <scriptname> [-v | --version]
  * Returns the version number of the agent script, e.g.:
    * “**myplayer.py -v**” would return “**1.0**”

* <scriptname> [-m | --move] <data>
  * Returns a pipe-separated list of moves to be performed by the agent, e.g.:
    * “**myplayer.py -m ‘R015C027T2F0P0,R016C027T0F0P0, … R017C027T0F0P0’**” may return “**UL|UR**”

## Restrictions

The agent script must **NOT**:

* Write data to any place,
* read data from any source other than that provided by the host,
* call out to any service or include libraries unless pre-approved.

## Tools

To assist in developing your agent the following are provided:

* [souptester](https://github.com/spasticus74/SoupTester)- a cut-down, single player version of the game to aid in developing & testing,
* [playerstub.py](https://github.com/spasticus74/SoupTester/blob/master/playerstub.py) - a very basic agent script that implements the required interface but makes only random moves in response to the environment.

## FAQ

### Does eating restore only 1 HP?

Correct

### Can I "EAT|EAT"?

Certainly, however this will only be useful if there’s more than 1 food in a square.

### Can I get beyond 20 HP"?

Not yet. This is planned in future versions.

### How do I know I’ve reached the edge? I mean I know when C = 0 (or 1, whatever it is) I’m at the leftmost edge, but what about the rightmost?

The arena is very large, and the agents start towards the middle of it, so it’s very unlikely they’ll approach the edges. The arena is also surrounded with a wide border of lava squares which are extremely dangerous and should be avoided carefully.

### How is the game run?

Participating player agents are selected, along with a map, and the number of runs to be performed. As each turn is performed a log is written for each player agent. At the end of the game summary statistics are calculated and these are shared with all players. The individual player agent logs are only shared with the player.

Ten points are awarded for a win, two points for a tie. Scores are tracked on the [Soup10 leaderboard page](http://soup10game.com/leaderboard.html)

### When is the game played?

Each Friday afternoon the game will be run, and the results shared. This gives the players a week to tune/debug the performance of their agents before the next run.

### Can I have my agent tested outside a competition round?

Absolutely, just let me know and I’ll perform a run using just your agent or with some of the testing/reference agents.

### What maps are there?

There are several maps already available:

1. Default – randomly pre-generated with a balance between the four square types,
2. Desert - randomly pre-generated with a heavy slant towards Desert squares,
3. Forest – randomly pre-generated with a heavy slant towards Forest squares,
4. Grasslands - randomly pre-generated with a heavy slant towards Grassland squares,
5. Wetlands - randomly pre-generated with a heavy slant towards Water squares,

### Can I submit a map?

Certainly! You can send either a CSV file (100 rows of 100 columns) with the type for each square listed, or a 110px x 100px PNG file where each pixel represents a square by its colour.

### Where do I start?

Start by downloading 'playerstub.py' - a very simple agent that ignores the environment passed to it and generates its moves at random. This is obviously not ideal but does correctly implement the required interface. It is recommended to do some research on pathfinding algorithms such as “_Dijkstra’s Algorithm_”, “_A*_” and “_Q learning_”.

## Future development
Upcoming features include:

* Special items, such as health boosts,
* Player specified buffs, such as increased size, speed, etc.
* Player leaderboard