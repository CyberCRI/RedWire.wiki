# Writing IO Buffers

Following the RedWire philosophy, IO buffers communicate using a data-only interface. They can provide data to be read by game code, and can receive the modified data after the game code has had the chance to modify it. 

Furthermore, the only state that a IO buffer should contain regards its internal operation, and it should not share this state with the game. For example, the canvas IO buffer keeps track of the canvas layers and properties that have been set, so that it can avoid unnecessary rendering. But it does not provide this data to the game. Similarly, the keyboard and mouse IO buffers use the DOM event system to keep track of user input as internal state. 

The factory function that creates the IO buffer recieves a single "options" argument that can be used to specify any static configuration for the IO buffer (for example, canvas size and layers).

## Creating a new IO buffer

1.  IO buffers are recorded as attributes of the global object `GE.io`. You can see examples in `io.coffee`. An IO buffer is an object containing two attributes: `meta` and `factory`. The `meta` object can contain the `visual` parameter or `audio` parameter which should be set to `true` for all IO buffers that show things on the screen or play sound, respectively.

2.  IO buffers are created when the game loads (or reloads) by calling the `factory(options)` function and passing the options object to it. The factory function must return an object with three items: 

    a.  `provideData()` - Takes no arguments and returns the data to be given to the game code. For example, the keyboard IO buffer provides a list of keys that are down.

    b.  `establishData(data)`: Takes the data as manipulated by the game code. For example, the graphics IO buffer reads the list of shapes to be rendered on the screen.

    c.  `destroy()`: Called when the IO buffer should be cleanly stopped (before a reload, for example). All event listeners should be canceled, for example, or DOM elements removed. 

Optionally, the factory function can return an object that provides `enterPlaySequence()` and `leavePlaySequence()`. These functions are used to designate that the game will be playing for a while, and not just skipping from one frame to another. For example, sound is only played during a "play sequence".

3.  The game loop runs (often many times):
    1.  `provideData()` is called on each IO buffer
    2.  The game code is run
    3.  `establishData(data)` is called on each IO buffer

4. In case of reload, the IO buffers are stopped by calling `destroy()` on each one. 
