GamEvolve is very different from most other game engines, and so it is worth explaining the goal and design in more detail in order to understand how to contribute to it. 

## Barriers to Reusability and Modularity

The vision of gamEvolve is to be able to mix and match different games together, with the least conflicts possible. 

This goal appears easy to reach, and yet, as Rich Hickey explains well in [Simple Made Easy](http://www.infoq.com/presentations/Simple-Made-Easy), there are a few basic and recurring problems with the way that software (games included) are built. These problems are not related to testing, or documentation, or project management, or anything related to the _process_ of building software. Instead, the problems derive from the weak _abstractions_ offered by our programming languages, libraries, and environments. Rather, these abstractions make it difficult to reason about programs, even those that we wrote ourselves.
 
One of the principal culprits is mutable state, used by all imperative programming languages. Mutable state makes it difficult to mix different code together, because any new or modified code can interfere with the state that other code had been implicitly relying on. In multi-threaded and asynchronous programs, this problem is aggravated by the non-deterministic order of events, and the difficulty of tracking down what changed when. 

One traditional way to address this issue is through encapsulation, such as with object-oriented programming. By restricting what code can change what state, it should be possible to reason about who can change the state. In practice, however, this proves to be only partially true. First, many APIs simply put getters and setters around state, so that any code can indirectly change it. Second, object-oriented programming encourages the use of chaining objects together in to create structures that do computation. Therefore, the structure of the objects themselves becomes an additional layer of state (and a particularly difficult one to follow), and any change to the order of or links between objects can have arbitrary effects on the program.

In addition, encapsulation makes it difficult to change or extend the code later on. Barriers that have been built up around state, or even around access to object methods themselves must be circumvented to allow new use. The _correct_ way to address this problem is through extensive refactoring, a non-trivial task even if a battery of non-regressions tests have been written. Indeed, correct refactoring requires an exact knowledge of the system to be changed. Otherwise, [it quickly becomes a dangerous, time-draining task in itself](http://imgur.com/gallery/wGUTG).

_Time_ is another tricky issue to be wrestled with in our programming environments. As Rich Hickey explains in [Are We There Yet?](http://www.infoq.com/presentations/Are-We-There-Yet-Rich-Hickey), it is often difficult to perceive changes to state and react to them. In the imperative-programming world, tracking state changes often happen through events, such as in the Model-View-Controller pattern. But the order in which events are dispatched are not necessarily under the control of the programmer, and changing the type, number, and order to events requires understanding every single use of them throughout the program. Finally, state that can be changed at any time cannot be cached in a straightforward way.

## A New Approach

The approach of gamEvolve is not to abandon the imperative language and libraries that we are familiar with, but to sandbox them within a system that provides a sane notion of state and time.

### State

First, all state is immutable and sequenced. At each loop of the program, the program sends a sequence of patches to the state, that are then applied to create the new state. The old state is kept, however, so that the programmer can go back in time and replay the situation, or change the code and see what would have happened.

Next, all patches are tracked based on what code changed it. This allows us to both trace who changed what state after the fact, and to silence (mute) the changes of particular code to diagnose incorrect behavior.

### Code

Following a best practice in game development, this code of the game loop is structured into a tree. Most nodes are _actions_, which declare their parameters. In the spirit of dependency injection, the parameters can be bound to different sources, such as state, constants, assets, and even expressions of functions. 

Pure functions provide a particularly easy way to write reusable code. GameEvolve puts wrappers around pure functions that allows it to cache the results of long calculations. These functions can be called directly in the tree, or by actions.

By default, all actions are activated, but this can be overridden by _processes_. Processes can be used to align several actions into a sequence, or to run a certain action only for a given amount of time. Actions communicate indirectly with processes by sending signals - such as `DONE` or `ERROR`- up the tree.

Bind expressions are similar to LINQ, in that they can query and restructure data. The data is then available for child actions. For example, an action can be written to display a single object on screen, and then be called by the bind expression for each data element in an array.

In order to share code, trees can be copied between projects. 

### Input and Output

Handling input and output can be sandboxed in a similar way to state changes. Input and output are organized into _services_, which provide a data-only interface to the game code. Actions can react to mouse clicks or button presses, for example, by checking the input service state rather than by using asynchronous events. Drawing to the screen or changing the mouse cursor is done by setting the output state. In this way, the game code stays stateless, and all event management can be delegate to specially written services. Finally, the system can track which actions write to the output, in order to track down what action is drawing a given shape on the screen.
