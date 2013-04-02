Code Review
-----------

The goal of the code review is to:

- Insure the quality of the submission
- Inform others of changes to the project

Code reviewers should check the following things:

- All current regression tests pass
- Regression tests have been updated:
  - New features require new tests
  - Changed features require changed tests
  - Bug fixes should have tests that will find the bug if it sneaks back
- Syntax is harmonious with the rest of the file, if not the rest of the project
  - Syntax should roughly match standard style guides for the language in question, such as the [Coffeescript Style Guide] and the [Javascript Style Guide]
  - Consistency is more important than strict adhesion to the rules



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