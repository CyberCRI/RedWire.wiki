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