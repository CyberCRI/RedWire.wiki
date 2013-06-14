Services are the only way for code on the gamEvolve platform to read or write to the environment. Currently, we have created two input services (keyboard and mouse), and one output service (graphics using the canvas API), although many other services are possible, including sound and networking.

Following the gamEvolve philosophy, services communicate using a data-only interface. They can provide data to be read by game code, and can receive the modified data after the game code has had the chance to modify it. 

Furthermore, the only state that a service should contain regards its internal operation, and it should not share this state with the game. For example, the graphics service keeps track of the canvas layers and properties that have been set, so that it can avoid unnecessary rendering. But it does not provide this data to the game. Similarly, the keyboard and mouse services use the DOM event system to keep track of user input as internal state. 

The callback that creates the service can receive an "options" parameter that can be used to specify any static configuration for the service (for example, the graphics service has the order and names of layers set in the options).

# Existing services

## Keyboard service

The keyboard service is input-only. It provides the a single value:

*   `keysDown`: An object containing as keys all the keyboard keys considered pressed for this game loop. To find out which keycode to check for, check out [this keycode table].

## Mouse service

The mouse service performs input and output. It provides the following:

*   `down`: A Boolean value if the left-mouse button is currently down or not. There is no right-mouse button detection at this time. 

*   `position`: An object with `x` and `y` properties, describing the current position of the mouse cursor, relative to the upper-left corner of the game canvas.

## Graphics service

The graphics service is input and output, using the Canvas API. It can be configured with two options:

*   `size`: A 2-element array giving the width and height of the canvas in pixels. It defaults to 960x540.

*   `layers`: An array of layer names. The order is important, as each layer is considered as on top of the layers preceding it in the list. If no list is given, the services creates a single layer called "default".

On the input side, this configuration is provided to the game code. On the output side, the graphics service looks at a single parameter `shapes`, a list of shapes to draw. Each shape is an object, contains the following parameters:

* 


drawShape()


# Creating a new service

1.  Services register with the application using the `registerService()` function of `app.js`. The  function takes two parameters, a name and a callback to create the service.

2.  Services are created when the game loads (or reloads) by calling the callback function and passing the options object to it. The callback must return an object with three items: 

    a.  `provideData()` - Takes no arguments and returns the data to be given to the game code. For example, the keyboard service provides a list of keys that are down.

    b.  `establishData(data)`: Takes the data as manipulated by the game code. For example, the graphics service reads the list of shapes to be rendered on the screen.

    c.  `destroy()`: Called when the service should be cleanly stopped (before a reload, for example). All event listeners should be canceled, for example, or DOM elements removed. 

3.  The game loop runs (often many times):
    a.  `provideData()` is called on each service
    b.  The game code is run
    c.  `establishData(data)` is called on each service

4. In case of reload, the services are stopped by calling `destroy()` on each one. 


[this keycode table]: http://www.cambiaresearch.com/articles/15/javascript-char-codes-key-codes 