# Tutorials

## Getting Started

_Warning:_ As the new visual interface is still under development, it is currently better to create new games for the engine in a text editor. Also, the games are written using JSON files and short JavaScript functions. We assume here that you already know how to write basic JavaScript and JSON.

Follow the instructions in [Getting Started](Getting-Started) in order to download the platform onto your machine. We suggest using Google Chrome to run the game engine, although Firefox is also supported. As described on the page, you can see the editor by browsing to [localhost:2403/](http://localhost:2403)

## Hello World

First, switch to the "helloworld" project. You can do this in the editor by changing the end of URL from `?optics/` to `?helloworld/`. The interface should load up, and you will see "Game Updated" in the top section of the screen. If you look at the Log in the bottom section, you will see the same message repeated. 

So far, so good, but you only see a white screen because the game currently is not doing anything at all!

### Drawing 

In a text editor, load up the file of the "main board", `platform/site/helloworld/mainBoard.json`. The main board describes the bricks of code that are run at each time step (each frame) in JSON format.

Currently you see only a single brick, a processor called `doInParallel`, which simply runs its children. We will now add a child brick which will draw a circle on the screen.

We will insert an element in the "children" array:

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": {
        "ios.graphics.shapes": "[{ type: 'circle', fillStyle: 'blue', position: [150, 200], radius: 100 }]"
      }
    }
  ]
}
```

Save the file and reload the browser, you should see a blue circle on the screen. The "emmitter" brick tells the engine to write values somewhere. The destination is on the left, in this case the graphics io that draws using the canvas. On the right is the value to draw, which is a shape described once again in JSON, and put into a string. 

At this point you can play around with the code within the browser. On the bottom pane, click "Main board". You will see the code you just wrote repeated there in an editor. Every time you change the code, the engine will take the changes into account. Try changing the color of the circle to red, for example, or adjust the radius.

### Mouse

Next, let's have the shape follow the mouse. To do so, simply change the position from the constant value `[150, 200]`to `ios.mouse.position`. In order to see the changes, you need to reload the browser, and then click play on the right. If you don't click play, the game code is only run once, and we want it to be run in a loop. 

As you may have figured out, `ios.mouse.position` returns the current mouse position, an array. 

We can also detect whether the mouse is pressed or not. For example, the code below changes the color to green when the mouse is down.

```javascript
    {
      "emmitter": {
        "ios.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: ios.mouse.down && 'green' || 'blue', position: ios.mouse.position, radius: 100 } }"
      }
    }
```

In order to check for mouse interaction with shapes, we can use the `detectMouse` processor, which we'll introduce later.

### Memory

Let's image that we want the circle to grow larger as we hold down the mouse button. In order to do this, we need to current state (the radius) and update it on each frame. In RedWire, all state is stored in the Memory, which is found in `memory.json`.

Load up `memory.json`, which is currently an empty JSON object `{}`. Add an attribute `size`. 

```javascript
{
    "size": 10
}
```

Now we can change our game code to use this radius. In `mainBoard.json`, change the radius to equal `memory.size`.

```javascript
    {
      "emmitter": {
        "ios.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: 'blue', position: ios.mouse.position, radius: memory.radius } }"
      }
    }
```

When you test it, the circle will have shrunk. At this point, you can already play around with the size by modifying the state in the "Memory" window on the left pane. Note that you do have to pause the game in order to modify it.

Next, let's have the shape grow larger when the mouse is down. Just like we can send data to the screen using the `emmitter` chip, we can also update the memory in the same way. Add a second attribute to the emmitter chip that increments the memory at each step:

```javascript
    {
      "emmitter": {
        "ios.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: ios.mouse.down && 'green' || 'blue', position: ios.mouse.position, radius: memory.size } }",
        "memory.size": "memory.size + 1"
      }
    }
```

In addition to the shape getting bigger, you'll also notice many more messages in the Log below, similar to:

```
LOG: 20:32:36 Memory patches are: [{"replace":"/size","value":11}].
LOG: 20:32:36 Memory patches are: [{"replace":"/size","value":12}].
LOG: 20:32:36 Memory patches are: [{"replace":"/size","value":13}].
LOG: 20:32:36 Memory patches are: [{"replace":"/size","value":14}].
```

These messages tell you in what way the memory is being changed. When you pause the game, you'll see the memory on the left has grown larger, and indeed you can change it once again a smaller value if you want it to see it grow larger.

Since you can use almost any JavaScript code, you can make the circle grow larger by changing `radius: memory.size` to `radius: 2 * memory.size` or indeed change `memory.size + 1` to `memory.size * 1.1`.

### Processors

Of course, now our circle is growing larger all the time, although we want it only to do so when the mouse button is pressed. We could do so similar to the way that we handled the circle color, but now let's try a different approach.

First, separate out the incrementation into its own emmitter chip, like so: 

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": {
        "ios.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: ios.mouse.down && 'green' || 'blue', position: ios.mouse.position, radius: memory.size } }"
      }
    },
    {
      "emmitter": {
        "memory.size": "memory.size + 1"
      }
    }
  ]
}
```

We now have two emmitter chips instead of one, but the effect is exactly the same. Next, let's add an "if" processor above it:

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": {
        "ios.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: ios.mouse.down && 'green' || 'blue', position: ios.mouse.position, radius: memory.size } }"
      }
    },
    {
      "processor": "if",
      "params": {
        "in": {
          "value": "ios.mouse.down"
        }
      },
      "children": [
        {
          "emmitter": {
            "memory.size": "memory.size + 1"
          }
        }
      ]
    }
  ]
}
```

What is all this "processor" stuff? An `processor` is another type of chip you can put in the main board, just like `emmitter`. Processors have input pins, which can be assigned constants, values from the memory or ios, or indeed any combination of those using JavaScript expressions. They also have output pins that can be sent to the memory or ios such as graphics.

In this case, our `if` processor takes a single pin called `value`, which it uses to check if its children should be executed or not. We can easily flip the behavior by changing it to `"value": "!ios.mouse.down"`.

Let's say that once the the circle reaches a certain size, we'd like to make it shrink. We'll need to keep track of the direction that the shape is moving, so let's add that to the memory:

```javascript
{
    "size": 10,
    "direction": "grow"
}
```

Back in the main board, we'll change the expression we give to the `if`, and add a second child. Just like an "else" statement in many programming languages, the second child of an `if` processor will be run if the value is false.

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": {
        "ios.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: ios.mouse.down && 'green' || 'blue', position: ios.mouse.position, radius: memory.size } }"
      }
    },
    {
      "processor": "if",
      "params": {
        "in": {
          "value": "memory.direction === 'grow'"
        }
      },
      "children": [
        {
          "emmitter": {
            "memory.size": "memory.size + 1",
            "memory.direction": "memory.size > 100 ? 'shrink' : 'grow'"
          }
        },
        {
          "emmitter": {
            "memory.size": "memory.size - 1",
            "memory.direction": "memory.size < 10 ? 'grow' : 'shrink'"
          }
        }
      ]
    }
  ]
}
```

#### Mouse Interaction with Shapes

In order to handle mouse interaction with shapes, we can use the `detectMouse` processor. This processor takes several pins:

* Input:
    * shapes: A list of shapes to handle mouse interaction. The ones coming first in the list have priority over those placed later.
    * mousePosition: Tie this to `ios.mouse.position`
    * mouseDown: Tie this to `ios.mouse.down`
    * minimumDragDistance: The distance in pixels that the mouse has to move before we consider that a drag has begun. It defaults to 5 pixels.
* Input/output:
    * shape: The shape the player is interacting with, or `null` if there is no interaction.
    * state: "none", "hover", "pressed", "click", "startDrag", "drag", or "endDrag". When the mouse is away from the shape, it starts at "none". As the player brings the mouse over a shape, it goes into "hover". When the user presses the mouse down, the state becomes "pressed". If the player simply lets up the mouse button, then state becomes "click" for one frame, and then "none". If the player starts a drag, the state becomes "startDrag" for a single frame. Then it stays at "drag" as long as the mouse is down. When the user let's up the button, it goes to "endDrag" for one frame and then "none".

When you are dealing with several shapes at once, you can use the `meta` attribute of shapes to distinguish them from one another. The meta attribute can be any JavaScript object, including numbers, arrays, and strings.

#### When 

When you need to activate one of several processors depending on a single value, the `when` processor is more pratical then a bunch of nested `if` processors. It is similar to `switch` statements in C-like languages.

To use it, we just need to label the children of the `when` processor with the `name` attribute. In the following example, we'll take different processor depending on the value of the state output by the `detectMouse` processor we just presented:

```javascript
{
  "processor": "when",
  "params": {
    "in": {
      "value": "memory.mouseDetection.state"
    }
  },
  "children": [
    {
      "name": "hover",
      "emmitter": {
        "ios.mouse.cursor": "'pointer'"
      }  
    },
    {
      "name": "startDrag",
      "emmitter": {
        "memory.dragging": "true"
      }
    },
    {
      "name": "drag",
      "emmitter": {
        "ios.mouse.cursor": "'move'"
      }
    },
    {
      "name": "endDrag",
      "emmitter": {
        "memory.dragging": "false"
      }
    }
  ]
}
```

### Sequences

You can use also use processors to sequence things. This can more practical then using conditional chips like `if`. In the example below, we use a `doInSequence` processor that activates it child chips one by one, switching each time one is done. The `doWhile` chip activates it's children as long as the given value is true, and then sends a signal up to its parent saying that it is done.

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": {
        "ios.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: ios.mouse.down && 'green' || 'blue', position: ios.mouse.position, radius: memory.size } }"
      }
    },
    {
      "processor": "doInSequence",
      "params": {
        "in": {
          "activeChild": "memory.activeChild"
        },
        "out": {
          "memory.activeChild": "params.activeChild"
        }
      },
      "children": [
        { 
          "processor": "doWhile",
          "params": {
            "in": {
              "value": "memory.size < 100"
            }
          },
          "children": [
            {
              "emmitter": {
                "memory.size": "memory.size + 1"
              }
            }
          ]
        },
        { 
          "processor": "doWhile",
          "params": {
            "in": {
              "value": "memory.size > 10"
            }
          },
          "children": [
            {
              "emmitter": {
                "memory.size": "memory.size - 1"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

You'll also need to add the `activeChild` attribute to the memory, which `doInSequence` uses to keep track of which of its children is running at a given time. We'll initialize it to `0`, since it's the first child that is running:

```javascript
{
    "size": 10,
    "activeChild": 0
}
```

### Transformers

In addition to the standard JavaScript functions provided by the browser, we can also call our own functions, called Transformers. For example, let's change our example to draw the circle a bit away from the mouse cursor:

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": {
        "ios.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: ios.mouse.down && 'green' || 'blue', position: transformers.subtractVectors(ios.mouse.position, [100, 100]), radius: 100 } }"
      }
    }
  ]
}
```

Here, we call `transformers.subtractVectors(a, b)`, which takes returns the equivalent of `a - b`, but which must to be expressed in JavaScript as `[a[0] - b[0], a[1] - b[1]]`. 

Another transformer that is commonly used is `drawShapes`. This must be called in order to draw several shapes from different chips.

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": {
        "ios.graphics.shapes": "transformers.drawShape({ type: 'circle', fillStyle: 'blue', position: ios.mouse.position, radius: 100 })"
      }
    },
    {
      "emmitter": {
        "ios.graphics.shapes": "transformers.drawShape({ type: 'rectangle', strokeStyle: 'black', lineWidth: 5, position: [100, 100], size: [400, 300] })"
      }
    }
  ]
}
```

Transformers behave basically the same as standard functions, except they are "pure", meaning that are referentially transparent and cannot modify their pins.

### Looping using foreach

Let's say you have a list of objects, and you want to perform the same operation, like generating and drawing a shape, for each one. We could use a transformer that generates a this list of shapes, and pass that to `transformers.drawShapes()`. Or, we could "loop" over the list with a `foreach` chip.

Replace the contents of `mainBoard.json` with the following:

```javascript
{
  "foreach": {
    "from": [100, 200, 300],
    "bindTo": "offset"
  },
  "children": [
    {
      "emmitter": {
        "ios.graphics.shapes": "transformers.drawShape({ type: 'rectangle', position: [bindings.offset, 100], size: [50, 50], fillStyle: 'green' })" 
      }
    }
  ]
}
``` 

The `foreach` chip takes at least two pins: `from` is the array or object that is should loop over, and `bindTo` is the variable (or "binding") that it should the current value into. Like processors, `foreach` chips can have children. What's new here is that these children are run repeatedly, once for each value of the list. Within the children, we can access the bindings via the `bindings` object, which in this case contains either 100, 200, or 300. Like the other chips, children of `foreach` nodes are run concurrently, and not necessarily in order.

When you reload the browser you should see 3 green squares drawn on the screen. By adding more values to `from`, you can draw more boxes.

If you need to know the index of the array or object, you can do so by adding an `index` pin to the `foreach` chip. In the case of arrays, the index will contain numeric values starting with 0, and with objects this will contain the string key.

```javascript
{
  "foreach": {
    "from": [100, 200, 300],
    "bindTo": "offset",
    "index": "offsetIndex"
  },
  "children": [
    {
      "emmitter": {
        "ios.graphics.shapes": "transformers.drawShape({ type: 'rectangle', position: [bindings.offset, bindings.offsetIndex * 100], size: [50, 50], fillStyle: 'green' })" 
      }
    }
  ]
}
```

You can also loop over values in the memory. Let's put those same values into `memory.json`:

```javascript
{
  "offsets": [100, 200, 300]
}
```

And now reference those in `mainBoard.json`:

```javascript
{
  "foreach": {
    "from": "memory.offsets",
    "bindTo": "offset",
    "index": "offsetIndex"
  },
  "children": [
    {
      "emmitter": {
        "ios.graphics.shapes": "transformers.drawShape({ type: 'rectangle', position: [bindings.offset, bindings.offsetIndex * 100], size: [50, 50], fillStyle: 'green' })" 
      }
    }
  ]
}
```

### HTML

The graphics io that we've shown before is practical for drawing shapes, but not for text and for forms. For that, you're better off using HTML and CSS. In the following example, we'll use a HTML file.

If you open asset.json, you'll see two assets referenced. The first is an HTML file called `controls`, and the second is a CSS file.

```javascript
{
    "controls": "assets/controls.html",
    "controlsCss": "assets/controls.css"
}
```

Assets are loaded automatically before the game starts. To show the HTML file, we can send it to the HTML io. Switch back to mainBoard.json and add the following:

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": { 
        "ios.html.emmitter.controls": "{ asset: 'controls' }"
      }
    }
  ]
}
```

This shows the HTML. The CSS does not need to be explicitly loaded. If you open up `helloworld/assets/controls.css`, you'll see that the styling is put under the #gameContent tag. This ensures that the style doesn't effect other parts of the game editor.

```css
#gameContent h1 {
    position: absolute;
    top: 25px;
    left: 330px;
}
```

Now let's make the HTML dynamic. First, we'll modify `assets/controls.html`:

```html
<h1>Hello <span data-text="data.name">World</span>!</h1>
```

Notice that we added a `span` with a special attribute `data-text`. This signifies that the text in the tag should be replaced with whatever `data.name`is. We then modify the board like so:

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "emmitter": { 
        "ios.html.emmitter.controls": "{ asset: 'controls', values: { name: 'Hector' } }"
      }
    }
  ]
}
```

Under `values`, we put all the data that is sent to the HTML template. We can also get information back from the template using forms. Change the HTML to the following:

```html
<div>
    <h1>Hello <span data-text="data.name">World</span>!</h1>
    How do you feel today? 
    <input data-value="data.feeling"></input>
</div>
```

Since we changed the HTML, let's update the CSS too:

```css
#gameContent div {
    position: absolute;
    top: 25px;
    left: 30px;
}
```

And the memory:

```javascript
{
    "form": {
        "name": "Hector",
        "feeling": ""
    }
}
```

With this setup, we can use a processor called `doInParallel`. It synchronizes memory values with those provided by the template. 

```javascript
{
  "processor": "doInParallel",
  "children": [ 
    {
      "processor": "updateHtmlTemplate",
      "params": {
        "in": {
          "htmlIo": "ios.html",
          "memoryValues": "memory.form",
          "assetName": "'controls'",
          "templateName": "'controls'"
        },
        "out": {
          "ios.html": "params.htmlIo",
          "memory.form": "params.memoryValues"
        }
      }
    }
  ]
}
```

When you run this code and enter something into the text box, you'll see the memory update with the same value.

Finally, you can use HTML buttons as well. For example, the following button will set the `done` value to `true` when the button is pressed:

```html
<button data-on-click="data.done">Done</button>
```

RedWire uses the excellent library [Rivets.JS](http://www.rivetsjs.com/) for the HTML templating. For more information, check out the [their documentation](http://www.rivetsjs.com/docs/). 

## Extending 

RedWire can be extended by writing your own processors and transformers. If need be, you can also write your own input and output ios. 

### Writing transformers

To write new transformers, open up `site/helloworld/transformers.js`. You'll see that transformers are written as simple JavaScript functions. Let's create a new transformer that returns the number pi to a given number of digits. Add a function to the end of `transformers.js` that looks like this:

```javascript
  givePiDigits: function(digitCount) {
    return Math.PI.toFixed(digitCount);
  },
```

Next, we'll add a variable to the memory that we can modify:

```javascript
{
  "pi": 0
}
```

And finally we'll wire it up into the main board:

```javascript
{
  "emmitter": {
    "memory.pi": "transformers.givePiDigits(3)"
  }
}
```

You can see that using a transformer in the main board is as simple as calling it as a "normal" function, as part of the `transformers` object. If you reload the browser you'll see `3.142` written to the memory.

From a transformer, you can call other transformers, using the variable `this.transformers`. You can also call the log function using `this.log`. For example:

```javascript
  givePiDigits: function(digitCount) {
    this.log(GE.logLevels.INFO, "Looking for pi...");
    return Math.PI.toFixed(digitCount);
  },
```

### Writing processors

There are two types of processors, those that have children and those who do not. Processors with children can control which of their children are active at a particulier time, whereas processors without children are simply executed once. Let's write one of each. 

First, load up `site/helloworld/processors.js`. Notice that it is a JavaScript file rather than a JSON file as you have seen up to now. That is because it contains JavaScript functions. Add this following just after the last processor in the list, `updateHtmlTemplate`:

```javascript
  sayHi: {
    paramDefs: { },
    update: function() { 
      this.log(GE.logLevels.INFO, "Hi there!");
    }
```


What we have done is create a processor with no pins which logs messages at every frame (the possible log levels are "ERROR", "WARN", "INFO" and "LOG"). You can see that the `update` function didn't take any arguments, but we can use `this` to access special properties such as `log`. 

In order to use this processor, we need to put it in the main board. Let's do that by replacing `mainBoard.json` with the following:

```javascript
{
  "processor": "sayHi"
}
```

You should see "Hi there!" written out to the console. If you hit play, the message will be repeated continously. Now let's say we want it to say our name. In order to get this information, we'll get it sent to us from the memory. Change the processor in `processors.js` to the following:

```javascript
  sayHi: {
    paramDefs: {
      "name": { direction: "in" }
    },
    update: function() { 
      this.log(GE.logLevels.INFO, "Hi there", this.params.name);
    }
  },
```

We added something to the section `paramDefs`, an object that lists the pins our processor takes. For each, we can give an direction: either "in", "out", or "inout". Pins labeled `in` are sent to the processor, but any modifications the processor makes to the pin are ignored.   

If you reload the browser at this point, you'll see an error message like `Error executing code: Error: Missing input pin value for processor: sayHi`. This is because we need to provide a value for the pin. One way to do that is to give a default value. Change our processor to the following:

```javascript
  sayHi: {
    paramDefs: {
      "name": { direction: "in", "default": "'Jonny Jon'" }
    },
    update: function() { 
      this.log(GE.logLevels.INFO, "Hi there", this.params.name);
    }
  },
```

Notice the extra quotes around `Jonny Jon`. This is necessary to define it as a string, rather than a number, an array, or some other kind of value.

We can also wire up the pin to a value in the memory. First, let's change `memory.json` to the following:

```javascript
{
  "name": "Billy Bob"
}
```

and now we'll change `mainBoard.json`:

```javascript
{
  "processor": "sayHi",
  "params": {
    "in": {
      "name": "memory.name"
     }
  }
}
```

If you reload the browser, you'll see "Hello Billy Bob". Of course, we didn't have to wire up the pin directly to the memory. Instead we could have used a constant value, or a function that modifies a value from the memory (such as putting it in uppercase). That's what makes this framework so flexible.

Now let's say we want to number these messages. If you are used to writing JavaScript, you would expect at this point to create a local variable that contains a counter. Because processors cannot contain their own state, we will need that counter stored in the memory, and passed to us via the memory. 

Let's change out processor definition in `processors.js`:

```javascript
  sayHi: {
    paramDefs: {
      "counter": { direction: "inout" }
    },
    update: function() { 
      this.log(GE.logLevels.INFO, "Hi there #", this.params.counter);
      this.params.counter++;
    }
  },
```

The `counter` pin is "inout", rather than just in, because we want the processor to be able to modify it. This means that we need to wire both the `in` and `out` sections of processor in the main board. But first we need to modify the memory:

```javascript
{
  "counter": 0
}
```

and the main board:

```javascript
{
  "processor": "sayHi",
  "params": {
    "in": {
      "counter": "memory.counter"
    },
    "out": {
      "memory.counter": "params.counter"
    }
  }
}
```

Since `counter` is an "inout" pin, we wired it to the the counter in the `out` section of the processor. The `params` argument provides the values of all the "out" and "inout" pins provided to the processor.

When you hit play, you should see the incrementing counter numbers both in the log messages and in the the memory itself.

Let's say that we only want this processor to execute every 5 frames. There are several ways to do it: 

* Modify the processor to only output every 5 times.
* Use an `if` processor as a parent, and set it's condition to `memory.counter % 5 > 0`.
* Write a custom processor to act as a parent.

Of these, the second solution is both the quickest, most readable, and the most generic approach. However, in this tutorial we'll take the 3rd solution, writing a custom processor, in order to illustrate how to do it.

First, let's modify `processors.js` so that our `sayHi` processor takes a name. We'll also add a new processor `doOnceInAWhile`: 

```javascript
  sayHi: {
    paramDefs: {
      "name": { direction: "in" }
    },
    update: function() { 
      this.log(GE.logLevels.INFO, "Hi there", this.params.name);
    }
  },

  doOnceInAWhile: {
    paramDefs: {
      "counter": { direction: "inout" }
    },
    listActiveChildren: function() { 
      if(this.params.counter % 5 > 0) return [];
      else return this.children;
    },
    handleSignals: function() { 
      this.params.counter++;
    }
  },
```

Since `doOnceInAWhile` is a processor with children, it has a different structure. Rather than an `update()` function, it has two other functions: `listActiveChildren()` is called first, to determine which processors will need to be run during this frame. The function should return an array of child names. By default, children are simply named by their place in the array, such as 0, 1, 2, etc. It is also possible to give them custom names by adding a `name` property in their JSON description.

In any case, when `listActiveChildren()` is called, `this.children` contains the array of names for its children. So in our case, we want to return `this.children` when we want our child chips to be run (we don't care how many children we have), and an empty array (`[]`) when we don't want any of them to be run.

The second function that our new processor takes is `handleSignals()`. This function is called _after_ all children chips have been run. It can be used to modify the memory, and also to take into account any signals sent up by the child processor. In this case, our processor doesn't send any signals, so we'll just increment the counter.

Now we'll modify the main board so that `sayHi` is a child of `doOnceInAWhile`:

```javascript
{
  "processor": "doOnceInAWhile",
  "params": {
    "in": {
      "counter": "memory.counter"
    },
    "out": {
      "memory.counter": "params.counter"
    }
  },
  "children": [ 
    {
      "processor": "sayHi",
      "params": {
        "in": {
          "name": "'Missy'"
        }
      }
    } 
  ]
}
```

Here, we added a "out" pin that updates memory.counter. Within this expression, `params` refers to the "out" pin, as modified by the processor `doOnceInAWhile`.

When you reload the browser and run this code, you should see the memory updating continously, and the `Hello Missy` message being logged every 5 frames.

Now let's imagine that `sayHi` wants to communicate that it has finished and should be called any more. To do this, we can have it send a _signal_ to its parent. Any value can be sent as a signal, but by default we use the signal `GE.signals.DONE` to indicate that a processor has finished. Sending a signal is as easy as returning a value from the `update()` function. Let's modify `processors.js`:

```javascript
  sayHi: {
    paramDefs: {
      "name": { direction: "in" }
    },
    update: function() { 
      this.log(GE.logLevels.INFO, "Hi there", this.params.name);
      return GE.signals.DONE;
    }
  },

  doOnceInAWhile: {
    paramDefs: {
      "counter": { direction: "inout" },
      "continue": { direction: "inout" }
    },
    listActiveChildren: function() { 
      if(!this.params.continue) return [];
      else if(this.params.counter % 5 > 0) return [];
      else return this.children;
    },
    handleSignals: function() { 
      if(this.params.counter < 60) {
        this.params.counter++;
      } 
      else {
        this.params.continue = false;
        return GE.signals.DONE;
      }

    }
  },
```

You can see that for `sayHi` we have it return the DONE signal at each frame when `update()` is called. We also changed `doOnceInAWhile` to add an extra pin called `continue`. In the `listActiveChildren()` function we check if the `continue` pin is false, in which case we always deactivate the children. Finally, the `handleSignals()` function sets the `continue` pin to false when the counter reaches a certain value. It also returns the DONE signal itself in this case.

If you run this code, you'll see log messages every 5 frames, but only until the counter reaches 60, at which point it will stop.

### Writing ios

All input and output (such as graphics, sound, and network requests) go through "ios". These ios have a special role within the framework, because they operate before and after the game code runs on each frame. Ios must keep track of the state of the system and synchronize this state with the game code. Because of this, ios must be crafted in a particular way, and are packaged directly with the game engine rather than with a particular game.

To write your own ios, check out the [Ios Interface documentation](Ios-Interface) and the `src/ios.coffee` file in the repository.

## More information

For more information on input/output, including drawing, HTML, charts, mouse and keyboard, check out our [Ios Interface](Ios-Interface). For a more theoretical brief, look at our [Manifesto](RedWire-Manifesto).

