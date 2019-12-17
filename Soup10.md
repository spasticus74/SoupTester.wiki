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

