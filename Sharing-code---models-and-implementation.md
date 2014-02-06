## Scope

Should apply to **all** code and assets in a project.


## Use cases

1. Start from an existing game and alter it
2. After creating a new game, pull code in from one or multiple other sources 
3. Following previous cases, update game based on changes made on to other sources 


## Implementation

* Copy and paste memory
    * Easiest method to implement, at least on the backend
    * Future changes to the source code do not get copied over automatically
* Package manager memory
    * Other code can be "imported" into project 
    * Projects have dependency chains, and susceptible to version conflicts
    * Future changes to the source code could be updated automatically, or require permission to do so (to avoid conflicts)
    * Could use http://jspm.io/ for package management, if not import (downloads directly from GitHub)


## Namespaces

* Useful for either implementation
* Could be tied to Github account and/or project


## Dependencies

* Many kinds:
    * Processors -> transformers
    * Transformers -> transformers
    * Main board -> processors, transformers, assets, memory
* Should be handled automatically as much as possible, or at least gracefully!