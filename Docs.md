Here is a tutorial on games creating. If you just want to make strategies, you can skip this page.

The main task of the game source is generating new game states by applying turns to previous states. In games with incomplete information, the whole game state shouldn't be provided to the strategies, so another function of the game source should represent the game state for a certain player. There are also some additional features like logging, providing statements and files for download.

The whole folder with the game should look like this:

```
.
├── config.json
├── downloads
│   └── classes.py
├── sources
│   ├── classes.py
│   └── game.py
├── statement
├── static
│   └── style.css
└── templates
    └── logs.html.j2
```

Let's look at each file in details.

## Config and statements

File *config.py* should contain settings of the game in JSON format. Here is an example of it for Tic-Tac-Toe problem.

```JSON
{
	"name" : "TicTacToe"
}
```

Yes, only one setting - the name of the problem.

*statement* file isn't very complicated too. This is just text file with problem statements, which will be displayed on the problem page.

## Game and classes files

GameState and Turn classes are defined in the *classes.py* file. This file is imported from strategies.

Game functions, which were described above, are defined in *game.py* file. Let's look in more detail on this file.

### Import

```python
from server.gameStuff import *
```

The game file must have in it copy of  *classes* module (in order to use GameState and Turn, it's important not to import it) and *gameStuff* module, where are defined verdict and some other needed classes.

### GameState
This is a class which is provided to strategies. This class should have empty constructor and methods:
```python
def fromString(self, s: str) -> None:

def toString(self) -> str:
```
Also, you can add some more methods, for example, the move validation, etc.

### Turn
This is a class with is returned by strategy. This class should have empty constructor and also methods *fromString* and *toString*.

### Full game state

There should be another class, which describes the game state, called *FullGameState*. The difference between *GameState* and *FullGameState* is that *FullGameState* class objects, unlike *GameState* ones, aren't given to strategies and may contain some secret information.

*FullGameState* must have empty constructor for game initialization.

Also, the game file must contain a function, which casts *FullGameState* to *GameState* for a current player.

```python
def gameStateRep(full: FullGameState, playerId: int) -> GameState
```

This is a signature of this function. Here and below *playerId* is an integer, which is equal to **0** for the first player and **1** for the second player.

### Making turns

Here is the signature of a function, which will apply turn to game state:

```python
def makeTurn(gameState: FullGameState, playerId: int, turn: Turn, logs = None) -> list:
```

This function should apply *turn* of player *playerId* to *gameState* and save it to *logs* (if they aren't **None**). It should return return list with result of turn. The first value of this list should be *TurnState* class object, which is enum class, defined in *gameStruff*:

```
[TurnState, ...]
```

There are three possibilities:

* The turn isn't correct. In this case, the function should return ```[TurnState.Incorrect]```.

* The game ends after this turn. The function should return ```[TurnState.Last, [Result1, Result2]]```, where *Result1* and *Result2* are *Result* class objects from *gameStuff*, which describe result of corresponding players. *Result* class will be described in details later.

* The turn is correct and the game continues. The function should return ```[TurnState.Correct, newGameState, player]```, where *newGameState* is new *FullGameState* and *player* is id of next player, which will make turn.

### Strategy verdict class

*StrategyVerdict* class describes some strategy verdict. List of them can be found [here](https://github.com/m20-sch57/strategy-trial/wiki/Testing-verdicts). It is enum class with such values:

* Ok
* IncorrectTurn
* TimeLimitExceeded
* Failed
* ImportFail
* PresentationError

### Result class

Result class object describes result of strategy in game.

**Attributes**

* verdict (StrategyVerdict) – verdict of the strategy

* score (int) – score of the strategy

**Constructor**

```python
def __init__(self, Verdict: StrategyVerdict = StrategyVerdict.Ok, Score: int = 0)
```

It makes attributes of class object equal to given ones.

**Methods**

```python
def goodStr(self):
```

Returns string representation in format ```verdict (score)```

### Constants

```python
MaxScore = 100
TimeLimit = 1
TurnLimit = 100
```

There should be defined three constants.

*MaxScore* is the maximal score, which a strategy can get. This score is used for the case when one of the strategies gets an unexpected verdict (not OK).

*TimeLimit* is the maximal time for a strategy per one turn (in seconds).

*TurnLimit* is the maximal number of turns in one game. If this limit is exceeded, the game will end and both players will get verdict *OK* and score **0**. Now it's impossible to change it, so if you want to customize the behavior in this case, you should make turn limit in the GameState class (but this constant must be defined anyway).

### Making logs

There should be defined *Logs* class with empty constructor for empty logs with the following methods:

```python
def processResults(self, results):
```

This function runs after game end. *results* is array with two *Result* class objects – results of players. 

```python
def show(self, probId, baseParams):
```

This function should show logs to users and will be described later.

In order to change logs during the game you can create additional functions for this, for example, *update* (see sample).

## Downloads

In *downloads* folder you can store files, which will be open for downloading for all users. It's highly recommended to add there *classes.py* file.

## Showing logs

Game logs are showed by rendering Jinja 2 template, which is stored in *templates* folder. It could use CSS or any other files, which should be stored in *static* folder.

### Problem saving

Each problem has its unique id. After deploying problem to server its files will be stored in the following directories:

```
sources/* -> problems/{probId}/*
downloads/* -> app/downloads/{probId}/*
templates/* -> app/temlpates/problems/{probId}/*
static/* -> app/static/problems/{probId}/*
```

The whole application is made with Flask framework and app is folder, where the application is located. So, path to template is ```problems/{probId}/template-name.html.j2```.

### Game file modification

In order to show logs, game file should import this:

```python
from app import app
from flask import render_template
import os
```

This is an example of *show* function:

```python
def show(self, probId, baseParams):
    with app.app_context():
        logPath = os.path.join('problems', str(probId), 'logs.html.j2')
        data = render_template(logPath, fieldLog = self.fieldLog,
            res1 = self.results[0].goodStr(), res2 = self.results[1].goodStr(),
            strId = str(probId), **baseParams
        )
    return data
```

*probId* is id of problem on the server.

*baseParams* is dictionary with params, should be given to template renderer.

This function should return rendered Flask template with logs. It's recommended to put problem id to parameters in order to find CSS or static object.

Template must extend ```base.html.j2``` template to show site header.

## Deploying problem to server

Pack your game folder to ZIP archive, log in as admin, select *Add problem* page and submit your archive there.  If everything is ok, your game will be added to problemset. Congratulations!

## Sample archive

You can download this archive which is the template for your game archive: [sample.zip](http://m20-sch57.site/adanni/sample.zip)