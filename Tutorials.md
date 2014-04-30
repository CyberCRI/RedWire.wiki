# Tutorials

![logo](images/logo.png)

Welcome to RedWire, a new game engine dedicated to remixing and mashing up games. RedWire gives you the power to take games apart and put them together again in different ways. RedWire is pretty different than other game engines you may have used, so we made this tutorial to take you through how to use it.


## Step 1: Load RedWire

First off, RedWire is tested on [Google Chrome](https://www.google.com/chrome) and [Mozilla Firefox](http://www.mozilla.org/firefox). It may work well in other browsers, but for best results we recommend you use one of these two browsers.

In another browser window, goto http://redwire.io. You'll see a list of games diplayed there. Look for one called "Blank" by "micouz", and click the "remix" link. That will take you to a window where you can see the entire interface. 

![interface](images/interface.jpg)

At this point, you need to login. Hit the "Login" button in the upper-right, and then click "Register". Type in a username, email, and password and press "OK". 

Now the "Fork" button will become available. Press it and you will see that the top now says "Blank (version 1) by <username>".

While we're at it, let's make this game our by changing it's name. Click on the name "Blank" and type in something else, like "Super Circle Game", and click the checkbox. Now go ahead and save it by pressing the "Save" button on the upper-right. You'll see that we're now on version 2. 

So far, so good... now let's make the game actually _do_ something.


## Step 2: Draw a circle

In RedWire, every bit of functionality, every line of code, is contained within a _chip_. Like chips in electronics, each has _pins_ that can take values in and send them out. One of these chips is called the _IO buffer_. The _IO buffer_ lets the game interact with the outside world, including the player. For example, mouse movement, keyboard presses, graphics and sound all go through the IO buffer. 

Let's do something very simple: draw a circle on the screen. In order to do this, we need to put in a chip that sends the circle to the _canvas_ pin on the IO buffer. We'll use an emitter chip to do this. You can think of it like in the diagram below:

![emitter](images/emitter.png)

You'll find the emitter in the "Basic" tab in the Toolbox panel in the upper-right. Click it and drag it over to the board, where you can drop it on top of the "Play the game" chip. Once it's there, you can click the edit button ![edit](images/editButton.png).

This button will bring up a big dialog box where you can fill out what the emitter does. You can start by giving it a name on the top, like "Draw a circle". 

An emitter doesn't have any pins to start out with. To create one, press the plus button. The big black box is the _source_, where you provide the value that the emitter will send out. The smaller box on the right is the _destination_, where the emitter's pin is wired up to. In the destination on right, put in `io.canvas.shapes`. In the source box, put in the following code:

```javascript
transformers.drawShape({ 
    type: 'circle', 
    fillStyle: 'blue', 
    position: [150, 200], 
    radius: 100,
    layer: "fg"
})
``` 

The box should like the picture below:

![emitter dialog](images/emitterDialog.png)

When you hit OK, you'll see an error on the bottom, saying "Invalid layer for shape". That's because we haven't created a layer yet. Let's do that now. In the layers panel on the right, hit the plus button. Then click on "Layer name" and call it "fg". Press "Layer Type" and pick "canvas". 

![layers](images/layers.png)

Once you hit the checkbox, you should see a blue circle drawn in the middle. 

![blue circle](images/blueCircle.png)

Let's go back and look at the code that we wrote there. What we wrote there says to draw a shape of type "circle", filled in with blue, at the position [150, 200] in X, Y coordinates, with a radius of 100 and the layer "fg". 

You can play around with the different values for the position, radius and fill style (pretty much any CSS colors should do), and when you should save again. Next, let's make this interactive!


## Step 3: Follow the mouse

We can't get very far with a circle that doesn't move. In in order to do that, we can wire up our "Draw circle" chip to use current mouse position that's provided by the "mouse" pin on the IO buffer, like in the diagram below: 

![follow mouse](images/followMouse.png)

All we need to do it edit the chip, and change that static position `[150, 200]` to `io.mouse.position`. In the end, your code should look like this:

```javascript
transformers.drawShape({ 
    type: 'circle', 
    fillStyle: 'blue', 
    position: [150, 200], 
    radius: 100,
    layer: "fg"
})
```

In order to see what this does, hit the blue "play" button in the upper left of the screen. As you move the mouse around the game screen, the circle should follow you. 

You can keep the game playing as you edit the code, to change the color of the circle, for example. But an even more powerful approach is to record the game and then play it back again. To do this, stop the game and then hit the red "record" button that's right next to the play button. Now when you hit play again, RedWire is recording all the input that the player is giving. When you hit stop, the scroll bar will fill up with all the recorded frames. 

You can go back and see what happened by pulling the scroll bar, or by using the buttons to the right of the scroll bar. There's even a play back button ![play back button](images/playBackButton.png) that plays it back for you.

What's  powerful about the recording feature is that when you change the code, RedWire will _recalculate_ based on the the recorded input. To try this out, changed the color or the size of the circle being drawn. When you play back again, you will see that the new shape follows the same path that you took before. This feature saves you time when you need to see "what would have happened" given different code. 

Recording is great, but it does take RedWire longer to recalculate after each change. So press the orange "X" button to erase the recording when you're done.

## Step 4: React to the mouse button


### Writing ios

All input and output (such as graphics, sound, and network requests) go through "ios". These ios have a special role within the framework, because they operate before and after the game code runs on each frame. Ios must keep track of the state of the system and synchronize this state with the game code. Because of this, ios must be crafted in a particular way, and are packaged directly with the game engine rather than with a particular game.

To write your own ios, check out the [Ios Interface documentation](Ios-Interface) and the `src/ios.coffee` file in the repository.

## More information

For more information on input/output, including drawing, HTML, charts, mouse and keyboard, check out our [Ios Interface](Ios-Interface). For a more theoretical brief, look at our [Manifesto](RedWire-Manifesto).

