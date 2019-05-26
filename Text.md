Text has it's own 'namespace' in *graphics*, so to use text functions you would have to use the graphics.text namespace (object). There is a separate shader for text in case custom functionality is needed in the future, and currently there are is no way to load fonts.

So far, only one text method exists for drawing, and that is the most basic drawText function.  
```javascript
graphics.text.drawText(text = "HELLO WORLD", x = 50, y = 50, size = 30);
```
The size is just the height of the text in pixels, everything else is quite self explanatory.
