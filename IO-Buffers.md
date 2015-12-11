![logo](images/logo.png)

# IO Buffers

IO buffers are the only way for code on the RedWire platform to read or write to the environment. We use IO buffers for player interaction through the keyboard and mouse, drawing on the screen and playing sounds, and even interaction with other computers via networking.

## Keyboard 

The keyboard IO buffer is input-only. It provides the a single value:

*   `keysDown`: An object containing as keys all the keyboard keys considered pressed for this game loop. To find out which keycode to check for, check out [this keycode table].
*   `keysJustDown`: An object like `keysDown`, but containing only the keys that were first pressed this frame.
*   `keysJustUp`: An object like `keysDown`, but containing only the keys that just came up this frame.

Example: `if(io.keysDown["38"]) log.info("up arrow pressed");`

## Mouse 

The mouse IO buffer performs input and output. It provides the following:

*   `position`: An 2-element array `[x, y]`, describing the current position of the mouse cursor, relative to the upper-left corner of the game canvas.
*   `down`: A Boolean value if the left-mouse button is currently down or not. There is no right-mouse button detection at this time. 
*   `justDown`: A Boolean value if the left-mouse button was just pressed the last frame.
*   `justUp`: A Boolean value if the left-mouse button was just released the last frame.

Example: `if(io.mouse.justDown) log.info("the mouse was clicked at ", io.mouse.position);`

## Canvas

The canvas IO buffer has a pin for each layer which accepts a list of shapes to draw. Each shape is an object, which can contain the following attributes:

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

Example (sent to a layer pin like `io.canvas.fg`):
```javascript
[{ 
    // Draw gradient
    type: "rectangle",
    fillStyle: { 
        type: "linearGradient",
    // Position gradient on canvas, here [0, 0] to the mouse
        startPosition: io.mouse.position,
        endPosition: [0, 0],
        colorStops: [{
    // Define where color 1 and 2 mix
             position: memory.colorStop,
    // Create a array with transformers.makeRgbaColorCode and draw first gradient RGB color in memory
            color: transformers.makeRgbaColorCode(memory.color1, memory.color2, memory.color3, memory.color4)
            },
            {
            position: 1-memory.colorStop,
   // Draw second gradient RGB color in memory 
            color: transformers.makeRgbaColorCode(memory.color2, memory.color3, memory.color1, memory.color4)
        }]
    },
    position: [0, 0],
    size: io.canvas.size
}]
```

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
        *   `lineJoin` (optional): "bevel", "round", or "miter"
        *   `miterLimit` (optional): A number > 0
    *   `circle`:
        *   `position`: 2-element array
        *   `radius`: A number

Example (sent to a layer pin like `io.canvas.fg`): 
```javascript
[ 
    [ 
    // Draw box
    {
        type: "rectangle",
        size: [100, 200], // 100px wide, 200px tall
        fillStyle: "blue"
    },

    // Draw text at mouse position
    {
        type: "text", 
        text: "Hello World",
        fillStyle: "red",
        font: "40px Courier New",
        position: io.mouse.position
    }
]
}]
```
## Sound 

The Sound IO buffer plays audio clips, music, and 8-bit sound effects using the [jsfx.js library](https://github.com/egonelbre/jsfx). 

The Sound buffer uses a notion of _audio channels_, which act much like canvas layers. Depending on hte type of channel, the interface is a bit different:

- __clip__ - An audio clip, such as an OGG or MP3 file, stored as an asset. Audio clips are played until the end, and are not looped. To play a clip, send an array of objects to the channel. The objects can contain the following properties:
    - `asset`: The name of the audio asset to play
- __music__ - Longer-playing music, such as an OGG or MP3 file, stored as an asset. Music channels only play one piece of music at a time, and the music is automatically looped. To play music, send a single object to the channel. The object can contain the following properties:
    - `asset`: The name of the audio asset to play
- __fx__ - Old-school game sounds generated using the [jsfx.js library](https://github.com/egonelbre/jsfx). You can create a sound using [jsfx demo page](http://www.egonelbre.com/js/jsfx/), which will return a JavaScript description of the sound to generated. The channel expects an array of objects with the following properties:
    - `fx`: The JavaScript array created using the [jsfx demo page](http://www.egonelbre.com/js/jsfx/). For example: `["square",0.0000,0.4000,0.0000,0.3200,0.0000,0.2780,20.0000,496.0000,2400.0000,0.4640,0.0000,0.0000,0.0100,0.0003,0.0000,0.0000,0.0000,0.0235,0.0000,0.0000,0.0000,0.0000,1.0000,0.0000,0.0000,0.0000,0.0000]`

Examples: 

Play a single sound clip:
```javascript
[{
    asset: "crash.ogg"
}]
```

Play some music:
```javascript
{
    asset: "myMusic.mp3"
}
```

Play a JSFX sound:
```javascript
[{
    fx: ["square",0.0000,0.4000,0.0000,0.3200,0.0000,0.2780,20.0000,496.0000,2400.0000,0.4640,0.0000,0.0000,0.0100,0.0003,0.0000,0.0000,0.0000,0.0235,0.0000,0.0000,0.0000,0.0000,1.0000,0.0000,0.0000,0.0000,0.0000]
}]
```


## HTML 

The HTML IO buffer is used to display HTML and gather input from the user. It does this via the powerful two-way template bindings provided by [Rivets.JS]. It can be shown alongside other graphic layers such as canvas. It can be configured with two options:

*   `size`: A 2-element array giving the width and height of the canvas in pixels. It defaults to 960x540.

To use the HTML buffer, create an HTML layer using the Layers panel. This will control where the HTML layer is stacked compared to other layers, such as canvases. To show a layer, write to the corresponding pin in the `io.html` buffer.

Each pin is represented by an object with the following attributes: 

*   `asset`: The name of the HTML asset that is used as a template
*   `values`: An object mapping attribute names to the data associated with them. Values can be shown in the HTML, and also reflect updates made by the player (such as HTML form inputs). 
*   `initialValues`: Like `values`, but only set when the layer is first shown. This allows you to provide default inputs for HTML inputs such as text boxes, and let the player override them.  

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

To format your HTML templates, consider loading a new CSS file, which applies styles to the `#gameContant` div and its children. 


## HTTP 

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


## Time

The `io.time` buffer is useful for getting the current time, or measuring the time elapsed between two events. It returns the number of milliseconds since January 1st 1970. This makes it equivalent to calling `Date.now()` in JavaScript, except that it provides the same value for all chips running in the same frame.

To use it to measure time, use an emitter to store the value of `io.time` in memory, and then later use the difference between the new time and the previous time to know how many milliseconds have passed in the interval.


## Browser Location

The browser location buffer gives access to the current URL. This allows the developer to pass parameters to the game. For example a link like `http://redwire.io/game/bd02558e68c85865/play?externalId=1234` contains a the "externalId" parameter in the query string, that the game can use to pass to metrics data.

`io.location` provides a read-only object with the following properties:

* url - The complete URL, like `http://redwire.io/game/bd02558e68c85865/play?externalId=1234`
* protocol: The protocol, either `http` or `https` 
* host: The host, like `redwire.io`
* port: The port, like 80
* path: The path, like `/game/bd02558e68c85865/play`
* query: The query portion (following the question mark), split into an object for convenience. In the example above, this would be `{ externalId: "1234" }`
* hash: The hash, following the `#` sign   


## RedMetrics game analytics

RedWire is integrated with the open-sourcea and open-data game analytics service called [RedMetrics](https://redmetrics.io).

To use RedMetrics, first visit the website in order to [create a new game and a new game version](https://redmetrics.io/admin/gameVersion). Copy the unique IDs that the website provides, you'll need them later.

Next, switch back to the editing view of your RedWire game. Configure the RedMetrics service in the IO panel in the lower-right of the game editing interface. Fill in `https://api.redmetrics.io` as the server name and paste the game version ID you copied earlier.

Already at this stage, RedMetrics will publish _snapshots_ of your gameplay at regular intervals. In order to send _events_ and provide detailed _player_ information, you need to send data to the `io.metrics` buffer.

The `io.metrics` buffer has a `player` attribute that defines the player information. This player defines an object with the following propertes:

* birthDate - Date. This date _must not_ be more exact than the nearest month and year. You can use the `Date().toISOString()` function to format it.
* region - String
* country - String
* gender - String (either "MALE", "FEMALE", or "OTHER")
* externalId - String that can be set by developers in order to link the player with another database. This _must not_ be a personally identifiable marker such as an email address.
* customData - Object containing arbitrary data. This _must not_ be contain personally identifiable markers such as name or exact address.

The `io.metrics` buffer also contains an `events` buffer. It's used much like drawing shapes using the `io.canvas` buffer. Each event is represented by an object with the following properties:

* type - String. Standard event types are: 
    * "start"
    * "end"
    * "win"
    * "fail"
    * "restart"
    * "gain"
    * "lose"
* customData - Any data structure. For "gain" and “lose” events, specifies the number of things are gained or lost.
* section - String. Section String describing what "level" the player was in when the event occured. Adding more elements separated by points specifiy the section within a hierarchy. For example, “level1.section2.subsection3”
* coordinates - Array. Coordinate where the event occurred 

## Survey

A popular way to distribute surveys is via Google Forms. RedWire has a feature for generating a link your Google Form survey that can pre-fill a form element with information provided by your game, such as a unique ID.

To use it, first create your survey with Google Forms. Then click the "Send Form" button, which will provide a link to send. We need to get the the ID, which is made up of the random letters and numbers found in the middle of the URL. For example, if the link is `https://docs.google.com/forms/d/1PLjYxyHhVo1B29PiMTyXK4L99C6dM_RebbKMKj5_jjY/viewform?usp=send_form` then the ID is `1PLjYxyHhVo1B29PiMTyXK4L99C6dM_RebbKMKj5_jjY`. 

Next, drag the `Show Survey Link` chip onto the board. The first pin, `survey`, is the unique ID that you just found, quoted as a string. The last pin, `ioSurvey`, should be set to `io.survey`. 

If you want RedWire to pre-fill one of the fields in your survey to include a unique ID such as the player ID from RedMetrics, you need to take a few more steps. First, create a text box that you want RedWire to fill in. Next, visit the actual survey by clicking "View Live Form" in Google Forms. Now right-click on the text box and pick "Inspect" (the actual commande depends on your browser). You should be able to see the HTML source code that generates the text box, which will look something like the following:

```html
<input type="text" name="entry.615108944" value="111" class="ss-q-short valid" id="entry_615108944" dir="auto" aria-label="External Id  " title="">  
```

What you're looking for is the "id" field. In this case, it is `entry_615108944`. Now copy that value, and put it as the string value of the `idField` pin. For the `idValue` pin, provide whatever you want to pre-fill the text field with. Now when the player clicks on the link, the survey will pre-fill with the value that you provide.

The survey link will show as long as the chip is active.
 

[this keycode table]: http://www.cambiaresearch.com/articles/15/javascript-char-codes-key-codes 
[Mozilla's demo]: https://developer.mozilla.org/samples/canvas-tutorial/6_1_canvas_composite.html
[Line styles details]: http://www.whatwg.org/specs/web-apps/current-work/multipage/the-canvas-element.html#line-styles
[Rivets.JS]: http://rivetsjs.com/