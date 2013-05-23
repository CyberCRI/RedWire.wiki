Our Git workflow
----------------


We follow a continuous-deployment process, based on the [GitHub Flow]. All development, new features as well as bug fixes, are done in separate branches (called "feature branches" below), and merged into the master branch via pull request on GitHub.

There are at least 2 parties involved in the process, the one who proposes changes and the one who reviews them.

To propose changes:

1. Clone the repository (requires you to fork it first, if you do not have direct push access)
  * `git clone https://github.com/CyberCRI/gamEvolve.git`
2. Create a (local) feature branch 
  * `git checkout -b MY_BRANCH_NAME`
3. Work on that feature and commit to it
  * `git commit -am "my commit message"`
4. Push that branch to GitHub
  * `git push -u origin MY_BRANCH_NAME`
5. Go to GitHub and create a pull request
6. If further commits are necessary, you can continue to commit and push that branch
7. Once the pull request is accepted, delete the local branch, as well as the reference to the remote one.
  * `git checkout master`
  * `git branch -d MY_BRANCH_NAME`
8. Drink a beer

To review changes:

1. Switch to the remote branch
  * `git fetch origin`
  * `git checkout MY_BRANCH_NAME`
2. Perform a code review (see the [code review guide](https://github.com/CyberCRI/gamEvolve/wiki/Code-review)). Any comments should be put into the pull request. Changes can be pushed to the feature branch. 
3. Compile
4. Test the feature.
5. Run regression tests ( see the [regression tests guide](https://github.com/CyberCRI/gamEvolve/wiki/Regression-Tests))
6. If all is well, accept the pull request and delete the remote branch. 
  - Depending on the changes, GitHub may be able to merge automatically. If not, you need to do it yourself:
      * `git checkout master`
      * `git merge MY_BRANCH_NAME`
      * `git push origin master`
7. Deploy! (see the [deployment guide](https://github.com/CyberCRI/gamEvolve/wiki/Deployment))
8. Drink 2 beers

Some other common commands:

- To return your branch to the version online (possibly losing local commits)
  * `git reset --hard origin/master`
- To list remote branches:
  * `git branch -r`
- To remove untracked (but not ignored) files, like after a merge:
  * `git clean -f` (or `git clean -n` to see what will be removed first)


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