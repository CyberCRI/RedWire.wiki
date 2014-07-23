![logo](images/logo.png)

# Standard Toolbox Reference

RedWire provides a set of common chips, transformers, and functions that you can use for your games. This page describes some of the most useful ones. If you are just starting with RedWire, you probably should check out the [Tutorials page](Tutorials) first.

## Switches

Switches control which of their child chips are activated. They can also gather signals from their child chips and change the activation accordingly. 

- __Do All__ - The most basic switch, it activates all of its children at each frame.
- __Do One at a Time__ - It activates a single child at once, until that child sends a `DONE` signal. Note that Emitters always send a `DONE` signal. It takes a single inout pin, that it uses to keep track of the index of the given child. It should be wired to a memory pin with an initial value of 0. 
- __Do for Some Time__ - Activates all of its children, and sends a `DONE` signal when a timer expires. It uses two pins for this: `time` is the given time (like the `io.time`, or a frame count), and `timer` is an inout pin that keeps track of the last time it began.
- __Do While__ - Runs a 
