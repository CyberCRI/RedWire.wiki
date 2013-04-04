Deployment
----------

As part of the continuous deployment process, the master branch should be deployed each time it is pushed to. Currently, there is no automatic deployment process. This should be fixed soon.

In the meantime, the following steps will deploy onto GitHub:

1. In a separate directory, checkout the `gh-pages` branch
  * `git clone https://github.com/CyberCRI/gamEvolve.git DEPLOY_DIR`
  * `cd DEPLOY_DIR`
  * If this is the first deployment ever done (i.e. the `gh-pages` branch doesn't exist):
      * `git checkout --orphan gh-pages`
      * `git rm -rf .`
  * Otherwise:
      * `git checkout gh-pages`
2. Delete the contents of DEPLOY\_DIR, and then copy the contents of `platform/site` folder of the SOURCE\_DIR into it
  * `rm -r *` (on *NIX systems)
  * `cp -r SOURCE_DIR/platform/site/* .`
3. Commit all changes to the `gh-pages` branch 
  * `git add -A`
  * `git commit -m "DESCRIBE MERGED BRANCHES"`
4. Deploy to GitHub
  * `git push -u origin gh-pages`
