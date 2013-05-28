## 1st step: Allow action reuse (focus on drag n' drop example):

- Current milestone: 
    - Functions (#118)
    - Expressions as JS functions (#11)
    - All JS is sandboxed (#41)
    - Actions - Have user write the body of the action function. This text will be wrapped in a function call that sends the parameters so they are immediately available. (#107)
    - Functions for checking if a shapes overlaps a point (#100)
    - Processes have named branches instead of simple array (#119)
    - Control structures for conditions (#120) 
- Focus on drag n' drop example
    - Add "supernodes" or "boards" (#100)
    - Implement drag n' drop (no issue yet)

- Open questions (grey areas)
    - What's the best way to implement drag n' drop?
    - How do supernodes work if they have private state? Does this conflict with parallel computation within binds?
    

## 2nd step: Implement moving squares game
- Perhaps done by Yann?
- New features needed:
    - Link to external data service (http://datahub.io/)
    - Play-only mode 

- Open questions (grey areas)
    - What's the best way to record user events and send to data service? 


## 3rd step: Write basic GUI and test it with users (programmers, scientists, students, etc.) 

- New features
    - Debugging, graph drawing, etc.

- Open questions (grey areas)
    - How usable is the GUI?
    - Do users find the platform understandable? Focus on different types of users (not just existing programmers). Throw a game jam.
    - How long does it take users to transform one game into another?