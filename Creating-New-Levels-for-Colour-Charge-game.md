This page is aimed to show you how edit a level in the game [Colour Charge v3](https://redwire.io/game/c117a625bbced8ac/play), while teaching you some principes of logic within RedWire.

If you are interested in finding out more about creating games with RedWire, feel free to check the [tutorial](https://github.com/CyberCRI/RedWire/wiki/Tutorials). 

## Getting Started

To come back to basics, RedWire is an engine where you use bricks of code called "chips" that you connect in order to create your code without a lot of programming. If you like a feature used in another game, you can drag and drop them in your own project. This is called a "mashup".

Click on the "Remix Me With RedWire" button at the bottom of the page where you are playing the game, or just [follow this link](https://redwire.io/game/c117a625bbced8ac/edit) to edit Colour Charge v3.

You should arrive at a page like this:

![](images/colourCharge/02.png)

The interface is divided in 6 modulable windows:

  * A - The list of chips. It is the toolbox where we take the chips to drag and drop them on the board (E)
  * B - The game view
  * C - The memory. All your variables are located here
  * D - Assets of the game (images, sound, etc.)
  * E - The board. It is the list of instructions that will be read. It represents the logic of the game
  * F - The layers (graphic, sound, server, ...)

For the edition of levels, we only need the board and the memory.

## 1 - See what we will edit

![](images/colourCharge/03.png)

As you see, there are 3 chips in the Board. There format is: Icon; name; (Type); then a bunch of buttons.

The chip named "Display level preview" is a Splitter. This kind of chip goes through all instances of a memory. This one goes through all the instances of levels (each level basically). 

Let's UNMUTE it by clicking on the Unmute button that is currently red, turning it grey.

![](images/colourCharge/04.png)

We use this function in order to preview the level we will create. Now click on the pencil in the bunch of icons at the right of the Splitter.

The section "Split(required)" tells the Splitter what array it must go through. For the moment, it is "memory.allLevels[2]". That's means we access within memory the array called "allLevels" and we search specifically the instance 2 (the level two).

So what chip "Display level preview" is doing is displaying a preview of the level two. The number is the number of the level here:

![](images/colourCharge/05.png)

We use the Splitter to access the level 2. Lets open the level 2 and see what is within it.

![](images/colourCharge/06.png)

There are 16 elements, all of them have 3 arguments. Each of these 16 elements are a sphere, and the 3 arguments are the position in x, in y, and the color (between 1 and 6).

If you want to change a level, change the parameters of each sphere and then refresh the memory (by clicking on the board). The Splitter will allow you to see your changes without lunching the game.

When you are done modifying the level two (or another), lets mute the Splitter again and try your changes in game.
To do so, click on the blue button at the right of the RedWire logo.

![](images/colourCharge/07.png)

## 2 - Create a new level 

If you want to create a new level, just duplicate an instance in the "allLevels" array.

![](images/colourCharge/08.png)

If you want to create a new color sphere, just duplicate an instance within your level.

![](images/colourCharge/09.png)

## 3 - Saving your levels

To save your levels, you need to have your own copy of the game. To do so you have to login, then click on the button "Fork". That will create a copy of the original game on the server.

![](images/colourCharge/10.png)

To save your game, just click on the "Publish" button. That will save your changes and create a copy of the game in this list: https://redwire.io/game/list

## 4 - Let us know!

If you want to learn more about creating games with RedWire, feel free to check the [tutorial](https://github.com/CyberCRI/RedWire/wiki/Tutorials). 

If you've made your own levels, or ran into trouble along the way, please let us know by tweeting to https://twitter.com/redwireio

