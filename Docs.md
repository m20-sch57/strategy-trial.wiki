Here is a tutorial on games creating. If you just want to make strategies, you can skip this page.

The main task of the game source is generating new game states by applying turns to previous states. In games with incomplete information, the whole game state shouldn't be provided to the strategies, so another function of the game source is representation game state for a certain player. There are also some additional features like logging, providing statements and files for download.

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

File *config.py* should contain settings of the game in JSON format.