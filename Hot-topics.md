## "Functional reactive"-like computation

Example:

      a = makeA(b, c);  
      c = makeC(d + e);  
      e = makeE(f);  
      f = ...  
 
How to make sure, given a computation loop l(t0), and values a(t0), b(t0), c(t0) and so on, that on l(t1), a(t1) will have a value that takes into account b(t1), c(t1) and so on, like in functional reactive programming? In usual implementations, this is solved by *mutating the state directly* and by computing *"by logical order"*:  
  1. compute forces (including collisions, magnetism, wind pressure, whatever)  
  2. deduce acceleration from previous acceleration and new forces  
  3. deduce speed from previous speed and new acceleration  
  4. deduce position from previous position and new speed  

How would we proceed with an action-based architecture?

### Response

The "action-based" architecture gives you a few different ways to compute:

1. "Tools", or pure functions, that compute immediately.
2. "Actions", which can compute in parallel using the current state, and together create a new state. An action does not have access to another's actions computation result until the next time step. Actions can call tools.

Now back to the physics-engine problem posed. I see two solutions: 

1) Have a "simulate object" action that only takes the past time step into account, and computes the new position (and velocity, etc.) in the new time step. If this simulate object action is run in parallel for each object, the new time step will integrate all the changes.

2) Have one big "simulate everything" function that just calculates the new attributes of every object in the system. It can use any mutable state it wants, since it will be forgotten at the end of the computation. Have this function called by an action in order to update the state at each time step. 

Which solution is better probably depends on the physics computations involved. If you are using an existing library, for example, the 2nd solution will probably be easier to get working.

##Grouping information (logic, graphic)
Let's take the *"optics game"* example.  
The problem with our current action-based architecture is that information about an optical device is scattered across the entire code.  
There's code relative to devices, managing light transmission, in *drawLight*:  

    if(element.type == "wall")
    ...
    else if(element.type == "mirror")

there's code relative to devices, managing drag and drop, in *clickListener* (even though it's redirected through tools):  

    if(that.tools.isMovable(piecePressed, that.params.constants.unmovablePieces)) {

and there's of course code to display devices in *drawPiece*:  

    drawObject("pieces", that.params.type, 1, 50, that.params.col, that.params.row, that.params.constants.cellSize, that.params.constants.upperLeftBoardMargin, that.params.rotation);
  
How can we couple, or regroup, graphic and logic data?

### Response

Right now, the lack of a few key features is keeping us from decoupling the actions from each other in a nice way. Once expressions (#11), when/switch processes (#120), and potentially supernodes (#100) are implemented, we should be able to layout games in more logical ways.

For example, we could layout all mouse interaction in one branch of the graph, drawing in another branch, and physics calculations on yet another. Or, we could group things together by "object", so that the graphics, mouse interaction, and perhaps even physics go together (the physics could be done by defining a new "tool" function that handles a particular type of piece, for example).

However, the "action-based" approach is definitely not an object-oriented or component-based approach. And so there is not necessarily an easy way for an object to come pre-packaged with all the behaviors. On the other hand, we should gain much more flexibility, especially when modifying an existing system.

##Fusion Action-based + Component-based?
Let's explore the possibility to merge the advantages of the Action-based architecture (ABA) with the Component-based architecture (CBA). How can we have:
  - **the CBA grouping of methods and attributes** that enables to have all the code related to an object in 1 place without additional development of GUI
  - **the ABA deterministic behavior** that makes it easier to debug
?
  
### Response

Again, the "action-based" approach is definitely not an object-oriented or component-based approach. The whole point it to decouple functions and the data that they operate on. For more information, please watch http://www.infoq.com/presentations/Simple-Made-Easy  

There may very well be a way to merge the two approaches, but I don't have any ideas on that front.