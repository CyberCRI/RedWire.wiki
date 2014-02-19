## Prerequisites

* [Node.js](http://nodejs.org/)

* [NPM](https://npmjs.org/)

* Global installation of Deployd:
```
 sudo npm install -g deployd
```

## Getting the code

The branch that currently contains the last, fully-working version is the **master** branch. To get a local copy of the repository in a folder named _RedWireFolderName_, type:
```
 git clone https://github.com/CyberCRI/RedWire.git *RedWireFolderName*
```

## Downloading the dependencies

To get the project dependencies go to the client folder *RedWireFolderName*/client and then type:
```
 npm install
 bower install
```

## Build

To then compile the code as soon as it is edited, type in the same folder:
```
 grunt watch
```

## Deployment

To deploy it locally go to the server folder _RedWireFolderName_/server and then type:
```
 dpd -e dev
```

On Mac OSX with MongoDB already installed via Homebrew, this may not work due to a bug in deployd. In that case, you can use the `server/runProduction.coffee` script instead, which will launch it on port 5000.

## DB initialization

### 1 - Key generation
You first have to generate a dpd key. Go to the server folder _RedWireFolderName_/server and then type:
```
 dpd keygen
 dpd showkey
```
Copy the generated key.

### 2 - Pairing with the dashboard
In your browser, go to 
```
http://localhost:2403/dashboard/users/data/
```
Paste the key when requested.

### 3 - Admin user
Create an admin user.

### 4 - Game initialization
In your console, go to client folder, then type
```
tools/reset_db.coffee http://localhost:2403 *adminUserName* *adminPassword* games/*
```


## Test

To test RedWire, you just need to access *http://localhost:2403* from your browser.



## Frequently Encountered Errors

### Authorizations

Using ```sudo npm install```and ```sudo bower install``` instead of resp. ```npm install``` and ```bower install``` solve many issues.

### Errors during ```npm install```

- warnings ```npm WARN prefer global grunt-cli@0.1.12 should be installed with -g``` and ```npm WARN prefer global phantom-jasmine@0.3.0 should be installed with -g```

These warnings can be avoided by uninstalling and then globally re-installing these packages.
```
    npm uninstall -g grunt-cli
    npm install -g grunt-cli
    npm uninstall -g phantom-jasmine
    npm install -g phantom-jasmine
```

### Errors during ```bower install```

- errors due to git tags in bower.json

  The messages like this one ```bower error Tag b2024c14dc6336bc232e1bb0b124b6be26f2bbee is not a valid semver range/version``` are linked to tags in the bower.json file.
Check that your bower version is up-to-date (at least 1.x.x), try updating it. Check that it worked afterwards, because in some cases it may fail to update - see https://github.com/bower/bower/issues/892 .
```
    bower -v
```
If the version is < 1.0.0:
```
    npm update bower
```
If the version is still < 1.0.0:
```
    npm uninstall -g bower
    npm install -g bower
```
If it still fails, try removing the tags in the bower.json file, it _may_ solve the problem.

- errors due to bower cache

  The errors resulting in the type of messages ```angular status code of git: 128``` can be solved by purging bower's cache, by typing (on mac) ```rm -rf ~/.bower```.

- errors ```bower ENOTEMPTY``` and ```bower EACCES```

  This is due to bower's versions after 1.0.0. See https://github.com/bower/bower/issues/696.
  What worked once was the following:
  - first, allow write access to folders in which there is a problem
  - then, when this does not solve the problem because of an error ```bower ENOTEMPTY  ENOTEMPTY, rename path_to_some_bower_cache```, first delete this precise bower cache folder, then clean bower's cache, then bower install.

```
    sudo chmod -R a+w /Users/username/.cache/bower
    sudo chmod -R a+w /var/folders/_h/
    
    rm -rf /var/folders/_h/.../T/username/bower

    bower cache clean

    bower install
```