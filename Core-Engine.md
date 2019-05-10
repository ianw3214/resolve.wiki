The core engine provides two basic utilities: engine initialization and setting states  
To initialize the engine, call the following function:
```javascript
engine.init();
```

## States

States hold data about parts of the game, and combined they make up the full game. Some examples are menu states, character selection states, cutscene states, and of course, the core game state(s). The main function that is used to set the state of the engine is the **setState** function. Additionally, the **start** function will also call the setState function so that the engine can be started at a given state. The function signature is as follows:

```javascript
engine.setState(state);
engine.start(state);
```

There are a few functions that should be defined in states in order to produce behaviour, namely the **init**, **close**, **update** and **draw** functions. The *update* and *draw* functions should accept a parameter that represents the delta time since the last tick. An basic template is as follows:

```javascript
var menu = {
    background: null,
    tex: null,
    state: 0,
    init: function() {
        tex = graphics.loadImage("res/menu/background.png");
    },
    close: function() {
        // Clean up any resources here...
    },
    update: function() {
        if (input.keyPressed(87) || input.keyPressed(38)) {
            console.log("UP");
        }
        if (input.keyPressed(83) || input.keyPressed(40)) {
            console.log("DOWN");
        }
    },
    draw: function() {
        // DRAW THE BACKGROUND
        graphics.drawImage(tex, 0, 0, 640, 480);
    }
}
```