# Tutorials

## Getting Started

_Warning:_ As the new visual interface is still under development, it is currently better to create new games for the engine in a text editor. Also, the games are written using JSON files and short JavaScript functions. We assume here that you already know how to write basic JavaScript and JSON.

Follow the instructions in [Getting Started](Getting-Started) in order to download the platform onto your machine. We suggest using Google Chrome to run the game engine, although Firefox is also supported. Most browsers will require you to run a local web server in order to access the code, such as Lighttp, Apache, or Python's SimpleHTTPServer. 

Assuming your server launches the game on port 8000, you can see the editor by browsing to (localhost:8000/)[http://localhost:8000/]

## Hello World

First, switch to the "helloworld" project. You can do this in the editor by changing the end of URL from `?optics/` to `?helloworld/`. The interface should load up, and you will see "Game Updated" in the top section of the screen. If you look at the Log in the bottom section, you will see the same message repeated. 

So far, so good, but you only see a white screen because the game currently is not doing anything at all!

### Drawing 

In a text editor, load up the file `platform/site/helloworld/layout.json`. The "layout" describes the bricks of code that are run at each time step (each frame) in JSON format.

Currently you see only a single brick, an action called `doInParallel`, which simply runs its children. We will now add a child brick which will draw a circle on the screen.

We will insert an element in the "children" array:

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": {
        "services.graphics.shapes": "[{ type: 'circle', fillStyle: 'blue', position: [150, 200], radius: 100 }]"
      }
    }
  ]
}
```

Save the file and reload the browser, you should see a blue circle on the screen. The "send" brick tells the engine to write values somewhere. The destination is on the left, in this case the graphics service that draws using the canvas. On the right is the value to draw, which is a shape described once again in JSON, and put into a string. 

At this point you can play around with the code within the browser. On the bottom pane, click "Layout". You will see the code you just wrote repeated there in an editor. Every time you change the code, the engine will take the changes into account. Try changing the color of the circle to red, for example, or adjust the radius.

### Mouse

Next, let's have the shape follow the mouse. To do so, simply change the position from the constant value `[150, 200]`to `services.mouse.position`. In order to see the changes, you need to reload the browser, and then click play on the right. If you don't click play, the game code is only run once, and we want it to be run in a loop. 

As you may have figured out, `services.mouse.position` returns the current mouse position, an array. 

We can also detect whether the mouse is pressed or not. For example, the code below changes the color to green when the mouse is down.

```javascript
    {
      "send": {
        "services.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: services.mouse.down && 'green' || 'blue', position: services.mouse.position, radius: 100 } }"
      }
    }
```

### Model

Let's image that we want the circle to grow larger as we hold down the mouse button. In order to do this, we need to current state (the radius) and update it on each frame. In gamEvolve, all state is stored in the Model, which is found in `model.json`.

Load up `model.json`, which is currently an empty JSON object `{}`. Add an attribute `size`. 

```javascript
{
    "size": 10
}
```

Now we can change our game code to use this radius. In `layout.json`, change the radius to equal `model.size`.

```javascript
    {
      "send": {
        "services.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: 'blue', position: services.mouse.position, radius: model.radius } }"
      }
    }
```

When you test it, the circle will have shrunk. At this point, you can already play around with the size by modifying the state in the "Model" window on the left pane. Note that you do have to pause the game in order to modify it.

Next, let's have the shape grow larger when the mouse is down. Just like we can send data to the screen using the `send` block, we can also update the model in the same way. Add a second attribute to the send block that increments the model at each step:

```javascript
    {
      "send": {
        "services.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: services.mouse.down && 'green' || 'blue', position: services.mouse.position, radius: model.size } }",
        "model.size": "model.size + 1"
      }
    }
```

In addition to the shape getting bigger, you'll also notice many more messages in the Log below, similar to:

```
LOG: 20:32:36 Model patches are: [{"replace":"/size","value":11}].
LOG: 20:32:36 Model patches are: [{"replace":"/size","value":12}].
LOG: 20:32:36 Model patches are: [{"replace":"/size","value":13}].
LOG: 20:32:36 Model patches are: [{"replace":"/size","value":14}].
```

These messages tell you in what way the model is being changed. When you pause the game, you'll see the model on the left has grown larger, and indeed you can change it once again a smaller value if you want it to see it grow larger.

Since you can use almost any JavaScript code, you can make the circle grow larger by changing `radius: model.size` to `radius: 2 * model.size` or indeed change `model.size + 1` to `model.size * 1.1`.

### Actions

Of course, now our circle is growing larger all the time, although we want it only to do so when the mouse button is pressed. We could do so similar to the way that we handled the circle color, but now let's try a different approach.

First, separate out the incrementation into it's own send block, like so: 

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": {
        "services.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: services.mouse.down && 'green' || 'blue', position: services.mouse.position, radius: model.size } }"
      }
    },
    {
      "send": {
        "model.size": "model.size + 1"
      }
    }
  ]
}
```

We now have two send blocks instead of one, but the effect is exactly the same. Next, let's add an "if" action above it:

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": {
        "services.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: services.mouse.down && 'green' || 'blue', position: services.mouse.position, radius: model.size } }"
      }
    },
    {
      "action": "if",
      "params": {
        "in": {
          "value": "services.mouse.down"
        }
      },
      "children": [
        {
          "send": {
            "model.size": "model.size + 1"
          }
        }
      ]
    }
  ]
}
```

What is all this "action" stuff? An `action` is another type of block you can put in the layout, just like `send`. Actions have input parameters, which can be assigned constants, values from the model or services, or indeed any combination of those using JavaScript expressions. They also have output parameters that can be sent to the model or services such as graphics.

In this case, our `if` action takes a single parameter called `value`, which it uses to check if its children should be executed or not. We can easily flip the behavior by changing it to `"value": "!services.mouse.down"`.

Let's say that once the the circle reaches a certain size, we'd like to make it shrink. We'll need to keep track of the direction that the shape is moving, so let's add that to the model:

```javascript
{
    "size": 10,
    "direction": "grow"
}
```

Back in the layout, we'll change the expression we give to the `if`, and add a second child. Just like an "else" statement in many programming languages, the second child of an `if` action will be run if the value is false.

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": {
        "services.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: services.mouse.down && 'green' || 'blue', position: services.mouse.position, radius: model.size } }"
      }
    },
    {
      "action": "if",
      "params": {
        "in": {
          "value": "model.direction === 'grow'"
        }
      },
      "children": [
        {
          "send": {
            "model.size": "model.size + 1",
            "model.direction": "model.size > 100 ? 'shrink' : 'grow'"
          }
        },
        {
          "send": {
            "model.size": "model.size - 1",
            "model.direction": "model.size < 10 ? 'grow' : 'shrink'"
          }
        }
      ]
    }
  ]
}
```

### Sequences

You can use also use actions to sequence things. This can more practical then using conditional blocks like `if`. In the example below, we use a `doInSequence` action that activates it child blocks one by one, switching each time one is done. The `doWhile` block activates it's children as long as the given value is true, and then sends a signal up to its parent saying that it is done.

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": {
        "services.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: services.mouse.down && 'green' || 'blue', position: services.mouse.position, radius: model.size } }"
      }
    },
    {
      "action": "doInSequence",
      "params": {
        "in": {
          "activeChild": "model.activeChild"
        },
        "out": {
          "model.activeChild": "params.activeChild"
        }
      },
      "children": [
        { 
          "action": "doWhile",
          "params": {
            "in": {
              "value": "model.size < 100"
            }
          },
          "children": [
            {
              "send": {
                "model.size": "model.size + 1"
              }
            }
          ]
        },
        { 
          "action": "doWhile",
          "params": {
            "in": {
              "value": "model.size > 10"
            }
          },
          "children": [
            {
              "send": {
                "model.size": "model.size - 1"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

You'll also need to add the `activeChild` attribute to the model, which `doInSequence` uses to keep track of which of its children is running at a given time. We'll initialize it to `0`, since it's the first child that is running:

```javascript
{
    "size": 10,
    "activeChild": 0
}
```

### Tools

In addition to the standard JavaScript functions provided by the browser, we can also call our own functions, called Tools. For example, let's change our example to draw the circle a bit away from the mouse cursor:

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": {
        "services.graphics.shapes": "{ shape1: { type: 'circle', fillStyle: services.mouse.down && 'green' || 'blue', position: tools.subtractVectors(services.mouse.position, [100, 100]), radius: 100 } }"
      }
    }
  ]
}
```

Here, we call `tools.subtractVectors(a, b)`, which takes returns the equivalent of `a - b`, but which must to be expressed in JavaScript as `[a[0] - b[0], a[1] - b[1]]`. 

Another tool that is commonly used is `drawShapes`. This must be called in order to draw several shapes from different blocks.

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": {
        "services.graphics.shapes": "tools.drawShape({ type: 'circle', fillStyle: 'blue', position: services.mouse.position, radius: 100 })"
      }
    },
    {
      "send": {
        "services.graphics.shapes": "tools.drawShape({ type: 'rectangle', strokeStyle: 'black', lineWidth: 5, position: [100, 100], size: [400, 300] })"
      }
    }
  ]
}
```

Tools behave basically the same as standard functions, except they are "pure", meaning that are referentially transparent and cannot modify their parameters.

### HTML

The graphics service that we've shown before is practical for drawing shapes, but not for text and for forms. For that, you're better off using HTML and CSS. In the following example, we'll use a HTML file.

If you open asset.json, you'll see two assets referenced. The first is an HTML file called `controls`, and the second is a CSS file.

```javascript
{
    "controls": "assets/controls.html",
    "controlsCss": "assets/controls.css"
}
```

Assets are loaded automatically before the game starts. To show the HTML file, we can send it to the HTML service. Switch back to layout.json and add the following:

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": { 
        "services.html.send.controls": "{ asset: 'controls' }"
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

Notice that we added a `span` with a special attribute `data-text`. This signifies that the text in the tag should be replaced with whatever `data.name`is. We then modify the layout like so:

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "send": { 
        "services.html.send.controls": "{ asset: 'controls', values: { name: 'Hector' } }"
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

And the model:

```javascript
{
    "form": {
        "name": "Hector",
        "feeling": ""
    }
}
```

With this setup, we can use an action called `doInParallel`. It synchronizes model values with those provided by the template. 

```javascript
{
  "action": "doInParallel",
  "children": [ 
    {
      "action": "updateHtmlTemplate",
      "params": {
        "in": {
          "htmlService": "services.html",
          "modelValues": "model.form",
          "assetName": "'controls'",
          "templateName": "'controls'"
        },
        "out": {
          "services.html": "params.htmlService",
          "model.form": "params.modelValues"
        }
      }
    }
  ]
}
```

When you run this code and enter something into the text box, you'll see the model update with the same value.

Finally, you can use HTML buttons as well. For example, the following button will set the `done` value to `true` when the button is pressed:

```html
<button data-on-click="data.done">Done</button>
```

GamEvolve uses the excellent library [Rivets.JS](http://www.rivetsjs.com/) for the HTML templating. For more information, check out the (their documentation)[http://www.rivetsjs.com/docs/]. 


## Extending 

TODO

### Writing action

TODO

### Writing tools

TODO

## More information

For more information on input/output, including drawing, HTML, charts, mouse and keyboard, check out our [Services Interface](Services-Interface). For a more theoretical brief, look at our [Manifesto](gamEvolve-Manifesto).
