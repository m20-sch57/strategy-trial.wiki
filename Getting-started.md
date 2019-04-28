Okay, you want to realize strategy for some cool game.

Let's find out what is strategy. Strategy is a function, which gets current game state and number of player, for which it needs to play.  This function returns turn, which strategy is going to make.

Of course, game states and turns are different for different games. Their description for certain game is available in its statement.

Now all strategies should be written on Python 3. Here is an example for simple strategy for Tic-Tac-Toe 3x3.

```python
from classes import *
import random

def Strategy(a: GameState, b: int) -> Turn:
    while True:
        i, j = random.randint(0, 2), random.randint(0, 2);
        if (a.a[i][j] == '.'):
            return Turn(i, j);
```

The strategy should include *classes* file, where is definition of classes of game state and turn. There should be function *Strategy* with given signature, which should return *Turn* class object.

This strategy makes random move, but you can create something more clever. HF & GL!

See also: [Testing verdicts](https://github.com/m20-sch57/strategy-trial/wiki/Testing-verdicts), [Tournaments](https://github.com/m20-sch57/strategy-trial/wiki/Testing-verdicts).