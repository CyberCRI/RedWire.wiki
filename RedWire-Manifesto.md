RedWire is very different from most other game engines, and so it is worth explaining the goal and design in more detail in order to understand how to contribute to it. 

## Barriers to Reusability and Modularity

The vision of RedWire is to be able to mix and match different games together, with the least conflicts possible. 

This goal appears easy to reach, and yet, as Rich Hickey explains well in [Simple Made Easy](http://www.infoq.com/presentations/Simple-Made-Easy), there are a few basic and recurring problems with the way that software (games included) are built. These problems are not related to testing, or documentation, or project management, or anything related to the _process_ of building software. Instead, the problems derive from the weak _abstractions_ offered by our programming languages, libraries, and environments. Rather, these abstractions make it difficult to reason about programs, even those that we wrote ourselves.
 
One of the principal culprits is mutable state, used by all imperative programming languages. Mutable state makes it difficult to mix different code together, because any new or modified code can interfere with the state that other code had been implicitly relying on. In multi-threaded and asynchronous programs, this problem is aggravated by the non-deterministic order of events, and the difficulty of tracking down what changed when. 

One traditional way to address this issue is through encapsulation, such as with object-oriented programming. By restricting what code can change what state, it should be possible to reason about who can change the state. In practice, however, this proves to be only partially true. First, many APIs simply put getters and setters around state, so that any code can indirectly change it. Second, object-oriented programming encourages the use of chaining objects together in to create structures that do computation. Therefore, the structure of the objects themselves becomes an additional layer of state, and one that can be particularly difficult to follow.

In addition, encapsulation is a barrier to changing or extending the code at a later stage. Walls that have been built up around state, or even around access to object methods, must be torn down or circumvented to allow new use. The _correct_ way to address this problem is through extensive refactoring, a non-trivial task even if a battery of non-regressions tests have been written. Indeed, correct refactoring requires an exact knowledge of the system to be changed. Otherwise, [it quickly becomes a dangerous, time-draining task in itself](http://imgur.com/gallery/wGUTG).

_Time_ is another tricky issue to be wrestled with in our programming environments. As Rich Hickey explains in [Are We There Yet?](http://www.infoq.com/presentations/Are-We-There-Yet-Rich-Hickey), current programming systems do not provide an easy way to perceive changes to state and react to them. In the imperative-programming world, tracking state changes often happen through events, such as in the Model-View-Controller pattern. But the order in which events are dispatched are not necessarily under the control of the programmer, and changing the type, number, and order to events requires understanding every single use of them throughout the program. 

## A New Approach

The approach of RedWire is not to abandon the imperative language and libraries that many programmers are familiar with, but to sandbox them within a system that provides a sane notion of state and time.

### State

First, all state is immutable and sequenced. At each loop of the program, the program sends a set of patches to the state, that are then applied to create the new state. The old state is kept, however, so that the programmer can go back in time and replay the situation, or change the code and see what would have happened. 

![state_sequence](images/diagrams/state_sequence.png)

If multiple patches are sent, they are applied in parallel. If any patches try to modify the same part of the state during the same loop, the conflict is detected and signaled.

![state_conflict](images/diagrams/state_conflict.png)

Next, all patches are tracked based on what code changed it. This allows the programmer to track down what code changed a particular part of the state after the fact, and to silence (or mute) the changes of particular code to diagnose incorrect behavior.

### Code

Following a best practice in game development, the code of the game loop is structured as a tree. Most nodes of this tree are _processors_, which have a single `update` function that is called every loop. Processors can only act on the environment via  their parameters. In the spirit of dependency injection, these parameters can be bound to different sources, such as state, constants, assets, and even expressions of functions. 

![processor_params](images/diagrams/processor_params.png)

When the processor modifies a parameter that is linked to the state, the change is sent as a patch to be applied for the next loop. No other processor in the tree sees the change until then. It is as if all processors are run in parallel.

![processor_state](images/diagrams/processor_state.png)

By default, all processors are run at every loop, but this can be controlled by _processes_. Processes are used to align several processors into a sequence, to run a certain processor only for a given amount of time, and to handle errors. 

![process_time](images/diagrams/process_time.png)

Before running the processors, processes are asked which of their children are activated. After being run, processors and processes send signals - such as `DONE` or `ERROR`- up to their parents. After the child processors complete, the parent processes are informed of the signals provided by their children, and can take processor such as modify the state so that at the next loop a different processor will be activated.

![process_sequence](images/diagrams/process_sequence.png)

Another type of node is _bind_, which can be used in two ways. First, they can be used to define symbols and provide parameter values for nodes beneath them in the tree. For example, the symbol `font` could be bound to `"Arial"` so that all child nodes will use this as a default value. 

![bind_var](images/diagrams/bind_var.png)

A more advanced use is to apply the same child processors with multiple sets of parameter values. For example, the "Draw Goomba" processor could be run for each of the goombas in an array. Similar to LINQ expressions, bind nodes are written as queries. Continuing the previous example, the bind expression could be written to only select goombas that are on the screen at the time. 

![bind_from](images/diagrams/bind_from.png)

Since pure functions are a great way to write reusable code with no side effects, gameEvolve lets programmers call these functions within processors, but also in bind expressions. 

### Input and Output

Typical imperative systems handle output through a mix of function calls and state machines (like OpenGL or the HTML Canvas API), and input through events. To provide a simpler abstraction for I/O, gameEvolve takes a different route, and sandboxes I/O within _ios_. Processors can read the data that ios provide as input, and write to the ios output, similar to how state is treated. But since ios are not stateful, the input data is recalculated before each new game loop, and the output is handled (or "emptied") at the end of it.

For example, perhaps there is a "Move Mario" processor reacts to button presses. By taking in the keyboard io as a parameter, it can check which keys are down and react appropriately. 

![io_keyboard](images/diagrams/io_keyboard.png)

There could also be a "Draw Goomba" processor that displays the enemy at its position. It does so by adding a new image to the list of shapes sent to the graphics io.

![io_graphics](images/diagrams/io_graphics.png)

One wonderful result of this design is that RedWire can record all user input, allowing the programmer to check what would have happened if the game was written differently. Another benefit is that the system can track which processor is drawing a given shape on the screen.
