Deployment
----------

As part of the continuous deployment process, the master branch should be deployed each time it is pushed to. Currently, there is no automatic deployment process. This should be fixed soon.

In the meantime, the following steps will deploy onto GitHub:

1. In a separate directory, checkout the `gh-pages` branch
  * `git clone https://github.com/CyberCRI/gamEvolve.git DEPLOY_DIR`
  * `cd DEPLOY_DIR`
  * If this is the first deployment:
      * `git checkout --orphan gh-pages`
      * `git rm -rf .`
  * Otherwise:
      * `git checkout gh-pages`
2. Copy everything in the `platform/site` folder of the SOURCE\_DIR to the DEPLOY\_DIR folder
3. Commit all changes to the `gh-pages` branch 
  * `git add -A`
  * `git commit -m "DESCRIBE MERGED BRANCHES"`
4. Deploy to GitHub
  * `git push -u origin gh-pages`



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