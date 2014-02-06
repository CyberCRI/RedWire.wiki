Multiplayer algorithms
======================

- Kinds of multiplayer games:
  - Simultaneous processor
  - Live turn taking
  - Offline turn taking (e.g. scrabble over mail)
- User experience
  1. User signs in (or gets an anonymous ID)
  2. User picks a game
  3. User is associated with a match 
    - Alternative is pick a match with friends or other criteria
  4. Once the launching criteria are reached (number of players, users say OK, timeout, ...) the match begins. 
  5. Once the match ends, the player returns to (3)
  6. If a user quits or times out, the player returns to (3)
- Responsibilities:
  - Matchmaking - Website component
  - Data sync - Server component (websockets or AJAX)


To research
-----------

- Can use xTribe for matchmaking and communication?
  - List our own rooms?
  - Run our own server?
  - How to define number of players and other criteria?


Questions
---------

- How should the game behave during debugging? Options:
  - Send a pause message to other users until play continues
  - ** All players go into debug mode at same time **
    - Requires extra level of synchronization
    - Who controls the debug?
    - Can all users change the current state manually?
  - No special mode, but risk inconsistencies
- How to handle shared vs. private data? Ideas:
  - Game uses user ID in order to update own ID
  - User-specific info that is shared but also "owned"
    - Types of memory-sync: None, Shared, Owned
    - All users see all owned, but cannot change others
    - Owned data in map (user ID -> data)
    - Have reference to their owned data?
    - Cannot have the shape of the memory changes during execution!
    - ** Alternative is pre-segreated spaces rather than tagging data **
- When does sync happen?
  - After each loop
- How are conflicts handled? 
  - Centralized: server makes a distinction
  - Decentralized: equal decision-making process
    - Assigned priority of users?




[GitHub Flow]: http://scottchacon.com/2011/08/31/github-flow.html
[Node.js]: http://nodejs.org/
[NPM]: https://npmjs.org/
[Coffeescript]: http://coffeescript.org/
[win-spawn]: https://npmjs.org/package/win-spawn
[Docco]: http://jashkenas.github.com/docco/
[Coffeescript Style Guide]: https://github.com/polarmobile/coffeescript-style-guide
[Javascript Style Guide]: http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml#Naming
[Beck's Directive]: http://c2.com/cgi/wiki?MakeItWorkMakeItRightMakeItFast
[Rich Hickey's notions of simplicity]: http://www.infoq.com/presentations/Simple-Made-Easy
[Bret Victor's ideas on understanding programming]: http://worrydream.com/LearnableProgramming/