The input system handles the interaction between the user and the game. The implementation is based on states, where the input state of the user is captured each tick and the game can update itself based on the state.

## Key Presses

To check if a key is pressed, use the **keyPressed** function. It takes in a key code and returns true if the key is pressed. [This website](https://keycode.info/) can be used to determine the numerical key codes.

Example usage:

```javascript
if(input.keyPressed(69)) {
    console.log("HELLO WORLD");
}
```

## Mouse Events

To get the screen coordinates of the mouse, there are two properties of the input object called *x* and *y* that can be directly accessed. Additionally, there is a flag that determines if a mouse button was pressed/released.

```javascript
// The x and y screen positions of the mouse
input.mouse.x;
input.mouse.y;
// Flag representing whether mouse is clicked
input.mouse.clicked;
```