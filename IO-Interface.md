IO buffers are the only way for code on the RedWire platform to read or write to the environment. Currently, we have created two input IO buffers (keyboard and mouse), and one output IO buffer (graphics using the canvas API), although many other IO buffers are possible, including sound and networking.

Following the RedWire philosophy, IO buffers communicate using a data-only interface. They can provide data to be read by game code, and can receive the modified data after the game code has had the chance to modify it. 

Furthermore, the only state that a IO buffer should contain regards its internal operation, and it should not share this state with the game. For example, the graphics IO buffer keeps track of the canvas layers and properties that have been set, so that it can avoid unnecessary rendering. But it does not provide this data to the game. Similarly, the keyboard and mouse IO buffers use the DOM event system to keep track of user input as internal state. 

The callback that creates the IO buffer can receive an "options" pin that can be used to specify any static configuration for the IO buffer (for example, the graphics IO buffer has the order and names of layers set in the options).

## Existing IO buffers

### Keyboard 

The keyboard IO buffer is input-only. It provides the a single value:

*   `keysDown`: An object containing as keys all the keyboard keys considered pressed for this game loop. To find out which keycode to check for, check out [this keycode table].

### Mouse 

The mouse IO buffer performs input and output. It provides the following:

*   `position`: An 2-element array `[x, y]`, describing the current position of the mouse cursor, relative to the upper-left corner of the game canvas.
*   `down`: A Boolean value if the left-mouse button is currently down or not. There is no right-mouse button detection at this time. 
*   `justDown`: A Boolean value if the left-mouse button was just pressed the last frame.
*   `justUp`: A Boolean value if the left-mouse button was just released the last frame.

### Graphics IO buffer

The graphics IO buffer is input and output, using the Canvas API. It can be configured with two options:

*   `size`: A 2-element array giving the width and height of the canvas in pixels. It defaults to 960x540.

*   `layers`: An array of layer names. The order is important, as each layer is considered as on top of the layers preceding it in the list. If no list is given, the IO buffers creates a single layer called "default".

On the input side, this configuration is provided to the game code. On the output side, the graphics IO buffer looks at a single pin `shapes`, a list of shapes to draw. Each shape is an object, which can contain the following pins:

*   `order (optional)`: A number. Within a layer, shapes with a higher order are placed on top of lower order ones. Defaults to 0.
*   `fillStyle` and `strokeStyle`: Contains properties for filling shapes and for drawing around shapes, respectively. One or both can be given. The values can be a CSS color value (as a string) or a gradient (an object).  If none is given, then that operation is not done (for example, if `strokeStyle is defined, but not `fillStyle`, then only the boundary of the shape will be drawn). If it is a gradient, the following properties apply:
    *   `type`: `radialGradient` or `linearGradient`
    *   For radial gradients, include the following properties:
        *   `start`: An object
            *   `position`: 2-element array
            *   `radius`: Starting radius
        *   `end`: An object
            *   `position`: 2-element array 
            *   `radius`: Ending radius
        *   `colorStops`: An array of objects containing
            *   `position`: A number between 0 and 1
            *   `color`: A CSS color value (string)
    *   For linear gradients: 
        *   `startPosition`: 2-element array 
        *   `endPosition`: 2-element array 
        *   `colorStops`: An array of objects containing
            *   `position`: A number between 0 and 1
            *   `color`: A CSS color value (string)
*   `translation` (optional):   A 2-element array
*   `rotation` (optional):   A number in degrees
*   `scale` (optional):   A single number or a 2-element array
*   `composition` (optional):  Sets the "globalCompositionOperation" for that shape. See [Mozilla's demo] for examples. 
*   `type`: The kind of shape to draw. For each shape, extra properties may apply, as described below:
    *   `rectangle`: A box. The following properties apply:
        *   `lineWidth`: The width of the line around the box (requires `strokeStyle` to be defined as well)
        *   `position`: 2-element array
        *   `size`: 2-element array
    *   `image`: A picture, stored an asset. The following properties apply:
        *   `position`: 2-element array
    *   `text`: A string or a Javascript value that can be transformed to JSON. The following properties apply:
        *   `font` (optional): A CSS string
        *   `textAlign` (optional): "left", "right", or "center"
    *   `path`: A polygon. The following properties apply (see [Line styles reference] for more details):
        *   `points`: An array of points to draw in a line or polygon. 
        *   `lineWidth` (optional): A number
        *   `lineCap` (optional): "butt", "round", or "square"
        *   `lineJoint` (optional): "bevel", "round", or "miter"
        *   `miterLimit` (optional): A number > 0
    *   `circle`:
        *   `position`: 2-element array
        *   `radius`: A number

To draw shapes, use the `drawShape()` transformer. This automatically adds the shape to the list of shapes that will be drawn at the end of the execution of the game code.

### HTML 

The HTML IO buffer is used to display HTML and gather input from the user. It does this via the powerful two-way template bindings provided by [Rivets.JS]. It can be configured with two options:

*   `size`: A 2-element array giving the width and height of the canvas in pixels. It defaults to 960x540.

By default the HTML is placed over the canvas layers using absolute positioning, so that it is always visible.

The HTML IO buffer interface has `out` and `in` objects. The first can be manipulated by game code to tell the IO buffer what HTML templates to display, and what data to use for them. The second provides the values entered by the user, useful in the case that the user can manipulate them (using form elements, for example). 

Both `out` and `in` are in the format `{ templateName: { asset: "", values: { name: value, ... }, ... }, ...}`

*   `templateName`: Replace this key with a unique name that you use for your template. 
*   `asset`: The name of the HTML asset that is used as a template
*   `values`: An object mapping attribute names to the data associated with them.

Here is an example HTML template, using a form. To understand it, it is worth look at the [Rivets.JS] documentation as well. 

    <p>Please enter a little information about yourself into the boxes below. Click "continue" when complete.</p>
    <p>Your age is</p>
    <input data-value="data.age"/>
    <p>Your gender is</p>
    <input id="radioMale" type="radio" name="gender" data-checked="data.gender" value="male"/>
    <label for="radioMale">Male</label>
    <br>
    <input id="radioFemale" type="radio" name="gender" data-checked="data.gender" value="female"/>
    <label for="radioFemale">Female</label>
    <br>
    <button data-on-click="data.done">Continue</button>

Notice that all values are bound to the `data` object. Rivets.JS allows other objects to be bound as well, but that is not supported in the current integration.

Rivets.JS uses direct function calls to handle DOM events, which is not compatible with RedWire. Instead, the target of the event (such as `data-on-click="form.done"` in the above example) is treated as a boolean. It is set to true for the tick immediately following the event firing, and false the rest of the time.

The "updateHtmlTemplate" transformer can be useful to gather form data from the player. The first time it is run, it displays the template using the values provided by the memory. After that, all data sent by the HTML IO buffer are copied over to the memory. It takes the following pins:

*   `htmlIo` (inout): A link to the HTML IO buffer
*   `memoryValues` (inout) : A link to the data used to fill the template
*   `assetName` (in): The name of the asset containing the template
*   `templateName` (in): A unique name for the template. 

To format your HTML templates, consider loading a new CSS file, which applies styles to the `#gameContant` div and it's children. 

### HTTP 

The HTTP IO buffer sends and receives HTTP requests in an asynchronous manner. Behind the scenes, it uses JQuery's AJAX methods.

It doesn't require any configuration options. To use it, add a new key to the `IO buffers.http.requests` object. The value should be an object with the following options:

* `url`: String - Should be absolute 
* `method`: String - `GET`, `POST`, `PUT` or `DELETE`. The default is `GET`. 
* `data`: String - Will be added to URL as pins for a GET request, or put into the request body otherwise.
* `contentType`: String - Content type of the request body. The default is `application/x-www-form-urlencoded; charset=UTF-8`
* `cache`: Boolean - If `false`, the IO buffer will attempt to bypass the browser's default caching behavior. The default is `true`.

Once the response comes back, the HTTP IO buffer will add a key in the `IO buffers.http.responses` object with the following object:

* `status`: String - The HTTP response code.
* If the request succeeded, then:
    * `data`: The body of the HTTP response, possibly parsed by JQuery into a JS object.
* Otherwise:
    * `error`: The error returned by the server. 

The response is allowed to persist in `IO buffers.http.responses` until it is removed by game code.

### Sound 

The Sound IO buffer plays audio clips, music, and 8-bit sound effects using the [jsfx.js library](https://github.com/egonelbre/jsfx). 

The Sound buffer uses a notion of _audio channels_, which act much like canvas layers. Depending on hte type of channel, the interface is a bit different:

- __clip__ - An audio clip, such as an OGG or MP3 file, stored as an asset. Audio clips are played until the end, and are not looped. To play a clip, send an array of objects to the channel. The objects can contain the following properties:
    - `asset`: The name of the audio asset to play
- __music__ - Longer-playing music, such as an OGG or MP3 file, stored as an asset. Music channels only play one piece of music at a time, and the music is automatically looped. To play music, send a single object to the channel. The object can contain the following properties:
    - `asset`: The name of the audio asset to play
- __fx__ - Old-school game sounds generated using the [jsfx.js library](https://github.com/egonelbre/jsfx). You can create a sound using [jsfx demo page](http://www.egonelbre.com/js/jsfx/), which will return a JavaScript description of the sound to generated. The channel expects an array of objects with the following properties:
    - `fx`: The JavaScript array created using the [jsfx demo page](http://www.egonelbre.com/js/jsfx/). It looks like `["square",0.0000,0.4000,0.0000,0.3200,0.0000,0.2780,20.0000,496.0000,2400.0000,0.4640,0.0000,0.0000,0.0100,0.0003,0.0000,0.0000,0.0000,0.0235,0.0000,0.0000,0.0000,0.0000,1.0000,0.0000,0.0000,0.0000,0.0000]`

## Creating a new IO buffer

1.  IO buffers are recorded as attributes of the global object `GE.io`. You can see examples in `io.coffee`. An IO buffer is an object containing two attributes: `meta` and `factory`. Meta only serves the purpose of containing the `visual` parameter, which should be set to `true` for all IO buffers that show things on the screen.

2.  IO buffers are created when the game loads (or reloads) by calling the `factory` function and passing the options object to it. The callback must return an object with three items: 

    a.  `provideData()` - Takes no arguments and returns the data to be given to the game code. For example, the keyboard IO buffer provides a list of keys that are down.

    b.  `establishData(data)`: Takes the data as manipulated by the game code. For example, the graphics IO buffer reads the list of shapes to be rendered on the screen.

    c.  `destroy()`: Called when the IO buffer should be cleanly stopped (before a reload, for example). All event listeners should be canceled, for example, or DOM elements removed. 

3.  The game loop runs (often many times):
    1.  `provideData()` is called on each IO buffer
    2.  The game code is run
    3.  `establishData(data)` is called on each IO buffer

4. In case of reload, the IO buffers are stopped by calling `destroy()` on each one. 


[this keycode table]: http://www.cambiaresearch.com/articles/15/javascript-char-codes-key-codes 
[Mozilla's demo]: https://developer.mozilla.org/samples/canvas-tutorial/6_1_canvas_composite.html
[Line styles details]: http://www.whatwg.org/specs/web-apps/current-work/multipage/the-canvas-element.html#line-styles
[Rivets.JS]: http://rivetsjs.com/
