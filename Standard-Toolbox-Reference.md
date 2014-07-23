![logo](images/logo.png)

# Standard Toolbox Reference

RedWire provides a set of common chips, transformers, and functions that you can use for your games. This page describes some of the most useful ones. If you are just starting with RedWire, you probably should check out the [Tutorials page](Tutorials) first.

## Switches

Switches control which of their child chips are activated. They can also gather signals from their child chips and change the activation accordingly. 

- __Do All__ (alias __Do Forever__) - The most basic switch, it activates all of its children at each frame. It never returns a `DONE` signal.
- __Do One at a Time__ - It activates a single child at once, until that child sends a `DONE` signal. Note that Emitters always send a `DONE` signal. It takes a single inout pin, that it uses to keep track of the index of the given child. It should be wired to a memory pin with an initial value of 0. 
- __Do for Some Time__ - Activates all of its children, and sends a `DONE` signal when a timer expires. It uses two pins for this: `time` is the given time (like the `io.time`, or a frame count), and `timer` is an inout pin that keeps track of the last time it began.
- __Do While__ - Activates all of its children as long as a certain condition holds. This condition is provided in the `value` pin. It also returns a `DONE` signal when the condition fails.
- __Do While__ - Activates all of its children as long as a certain condition holds. This condition is provided in the `value` pin. It also returns a `DONE` signal when the condition fails.
- __If__ - Activates its first child if the provided condition is true. If the condition is false, activates the second child (if it exists).
- __When__ - Like an _If_ switch, but without the "else" part.
- __Switch on Name`__ - Like an switch-case statement in many languages, activates one of its children depending on the current value it is tracking. It uses the "name" attribute of its children, which can be set to any JSON value, including strings, numbers, arrays, etc.
- __Limit Rate__ - Only activates its children once in a while. The pin `currentTime` should be set to `io.time` or a frame counter, `minTime` to the minimum amount of time between activations, and `lastTime` to a memory pin with an initial value of 0.

## Processors

Processors are chips that can take multiple input and output pins to handle certain kinds of behavior.

- __Move thing with arrow keys__ - Adjusts a 2D position when the user presses the arrow keys. The `keysDown` pin should be wired to `io.keyboard.keysDown`, `position` to the 2-element array you want to adjust, and `speed` the amount by which the position should change at each frame.
- __Change Parameter through Keyboard__ - Can be used to adjust a single number by different amounts, depending on which keys are pressed. It takes a `keyMap`, a JavaScript object that maps key codes to strings like `"+10"`, `"-5"`, or `"6"`. The symbox `+` indicates addition, and `-` means subtraction. Without these symbols, the parameter will be set directly to the given number.
- __Detect Mouse__ - Handles hover, click, drag, and drop of shapes. Takes an array of shapes to track in the `shapes` pin. The order of the shapes is important, as it will look for mouse behavior for the initial shapes before it detects behavior for the later ones. In most cases, you want your shapes to have a `meta` attribute to distinguish which one is being interacted with. When the processor detects mouse behavior, it sets the `shape` pin to the shape that is being interacted with. It also sets the `state` pin to the current phase of interaction. The possible states are the following:
    - `none` - Nothing happening
    - `hover` - The mouse is over a shape
    - `pressed` - The mouse is down over a shape
    - `startDrag` - The mouse has been pressed and moved at least `minimumDragDistance` away from the starting position, drag has begun. 
    - `drag` - Drag is underway.
    - `endDrag` - The mouse button has been released. The next frame the state will return to `hover`.

## Transformers

Transformers are functions that you can call in your chips. They must be "pure", meaning that they do not modify their arguments.

- `pointIntersectsShape(point, shape)` returns true if the provided 2D position collides with the given shape
- `shapesIntersect(left, right, assets)` returns true if the any of the objects in the left set intersect with the right set. The assets should be provided in case the shapes reference imagess.
- `coordinatesToString(coordinates)` returns the string of pretty-printed 2D vectors and `{x, y}` objects
- `distance(point1, point2)` return the distance between the two points 
- `getAssetSize(asset)` returns the size of a given image asset.
- `addVectors(a, b)` returns the addition of the 2D vectors
- `makeSpriteShape(spriteSheet, frame, position)` returns an image shape that will display a frame from the provided spriteSheet asset, set to the given position.
