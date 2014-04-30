# Tutorials

![logo](images/logo.png)

Welcome to RedWire, a new game engine dedicated to remixing and mashing up games. RedWire gives you the power to take games apart and put them together again in different ways. RedWire is pretty different than other game engines you may have used, so we made this tutorial to take you through how to use it.

## Step 1: Load RedWire

First off, RedWire is tested on [Google Chrome](https://www.google.com/chrome) and [Mozilla Firefox](http://www.mozilla.org/firefox). It may work well in other browsers, but for best results we recommend you use one of these two browsers.

In another browser window, goto http://redwire.io. You'll see a list of games diplayed there. Look for one called "Blank" by "micouz", and click the "remix" link. That will take you to a window where you can see the entire interface. 

![interface](images/interface.jpg)

At this point, you need to login. Hit the "Login" button in the upper-right, and then click "Register". Type in a username, email, and password and press "OK". 

At this point, the "Fork" button will become available. Press it and you will see that the top now says "Blank (version 1) by <username>".

While we're at it, let's make this game our by changing it's name. Click on the name "Blank" and type in something else, like "Super Circle Game", and click the checkbox. Now go ahead and save it by pressing the "Save" button on the upper-right. You'll see that we're now on version 2. 

So far, so good... now let's make the game actually _do_ something.


### Writing ios

All input and output (such as graphics, sound, and network requests) go through "ios". These ios have a special role within the framework, because they operate before and after the game code runs on each frame. Ios must keep track of the state of the system and synchronize this state with the game code. Because of this, ios must be crafted in a particular way, and are packaged directly with the game engine rather than with a particular game.

To write your own ios, check out the [Ios Interface documentation](Ios-Interface) and the `src/ios.coffee` file in the repository.

## More information

For more information on input/output, including drawing, HTML, charts, mouse and keyboard, check out our [Ios Interface](Ios-Interface). For a more theoretical brief, look at our [Manifesto](RedWire-Manifesto).

