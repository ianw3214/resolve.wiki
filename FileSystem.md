Currently, there is no real filesystem to the game engine.  
However, there is a function to load a file:
```javascript
// The callback is a function that will be called once the file is loaded
file.loadJSON(path, callback);
// The below example is code used for the animation system
file.loadJSON(entity.animation.path, function (response) {
    entity.animation.data = JSON.parse(response);
    entity.animation.loaded = true;
});
```