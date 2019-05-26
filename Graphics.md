The graphics system handles the rendering of all graphics in the game. The implementation is all based on WebGL, and most of the system just abstracts low level webGL code.

## Basics

There are two shaders that are created by default, the *shader_program* and *texture_shader* which renders simple colours and textures respectively.

## Drawing

The *drawRect* function draws a rectangle based on it's input.  
```javascript
graphics.drawRect(x = 10, y = 10, w = 30, h = 30, colour = [0.5, 0.5, 0.5, 1.0]);
```
The *drawImage* function draws an image based on it's input. The **texture** to be passed in should be loaded by the *graphics.loadImage* function.
```javascript
graphics.drawImage(graphics.loadImage("IMAGE.png"), x = 10, y = 10, w = 30, h = 30);
```
The *drawImage* function works simlarly to the drawImage function, but the source to draw from can be specified.
```javascript
let source = {
    target: {
        x: 0,
        y: 0,
        w: 10,
        h: 10,
    },
    // The w and h attributes represent the width and height of the original image
    w: 50,
    h: 50
}
graphics.drawImageSource(graphics.loadImage("IMAGE.png"), source = source, x = 0, y = 0, w = 30, h = 30) {
```

## Fullscreen

There are two functions that can set whether the game should be fullscreen or not.
```javascript
graphics.setFullscreen();
graphics.exitFullscreen();
```

## Text

Text has it's own 'namespace' in *graphics*, so to use text functions you would have to use the graphics.text namespace (object).

So far, only one text method exists for drawing, and that is the most basic drawText function.  
```javascript
graphics.text.drawText(text = "HELLO WORLD", x = 50, y = 50, size = 30);
```
The size is just the height of the text in pixels, everything else is quite self explanatory.

## Other Utilities

The following functions can retrieve the width/height of the current canvas:
```javascript
graphics.width();
graphics.height();
```