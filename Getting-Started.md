## Prerequisites

* [Redis](https://redis.io/)
* Possibly [MongoDB](https://docs.mongodb.com/manual/installation/) 
* [Node.js](http://nodejs.org/) - version 6 and up
* [NPM](https://npmjs.org/)
* Global installation of [Deployd](http://deployd.com/), bower, grunt-cli, and coffee-script:
```
 sudo npm install -g deployd bower grunt-cli coffee-script
```

## Getting the code

The branch that currently contains the last, fully-working version is the **master** branch. To get a local copy of the repository in a folder named _RedWire_, type:
```
 git clone https://github.com/CyberCRI/RedWire.git 
```

## Downloading the dependencies

To get the project dependencies go to the client folder `RedWire/client` and then type:
```
 npm install
 bower install
```

## Build

To then compile the code, type in the client folder:
```
 grunt build
```

If you will be making lots of changes, it is more convenient to have the code recompiled continuously. To do so, type:
```
 grunt watch
```

## Running

RedWire uses [deployd](http://deployd.com/) as a back-end, and another web server, such as [nginx](http://nginx.org/) as a front-end. In addition, RedWire uses the HTML5-mode URL rewriting mode in AngularJS in order to have easily sharable URLs. 

In practice, this means that:
* All request URLs starting with `/api` are forwarded onto the back-end (reverse proxy)
* All remaining requests to valid files can be served directly
* Any requests to invalid files (like `/` or `/game`) are served with `/index.html` 

### Running the backend

Go to the server folder `RedWire/server` and then type:
```
 dpd -e dev
```

If this works, the back-end will run on port 2403.

However, on Mac OSX with MongoDB already installed via Homebrew, this may not work due to a bug in deployd. In that case, you can use the `server/runProduction.coffee` script instead, which will launch it on port 5000. Don't forget to run MongoDB before launching deployd, or deployd will quit on the first connection attempt.

### Running the front-end

We use nginx to run the front-end, but you can probably use any web server you like. 

### Reverse proxy

We include a [sample nginx config file](https://github.com/CyberCRI/RedWire/blob/master/server/redwire.nginx.sample.conf) that shows you how to dispatch requests to the correct files or other servers. To use it, simply copy the sample config file to create your own, and load it with nginx. On OSX this can be done by adding an `include` directive into the `/usr/local/etc/nginx/nginx.conf` file. 

Again, you could likely use another web server can forward on requests to other services. We would appreciate any additional sample configurations!


## Initializing the database with games

On a fresh install there won't be any games in the database. Let's fix that!

### 1 - Key generation
You first have to generate a dpd key. Go to the server folder `RedWire/server` and then type:
```
 dpd keygen
 dpd showkey
```
Copy the generated key.

### 2 - Pairing with the dashboard
In your browser, go to the dashboard (the link below assumes that deployd is running on port 2403, but it could be 5000 if you are using the `runProduction.sh` script).

[http://localhost:2403/dashboard/users/data/](http://localhost:2403/dashboard/users/data/)

Paste the key when requested.

### 3 - Admin user
Create an admin user in the deployd dasboard. Click on "Data" under the Users collection, then type in a new user at the bottom. You'll need a username, a password, and check the "isAdmin" box to make it an admin user.

### 4 - Game initialization
There is a script called `tools/command_db.coffee` that can be used to import and remove from the database without going through the RedWire interface. Here we will use it to import games into the database.

You will need to have CoffeeScript installed. You can get it with `npm install -g coffee-script`

First, navigate to the client folder in your console.

In Mac or Linux you can type something like the following to import the latest games stored in GitHub (again, assuming deployd is on port 2403):

```
tools/command_db.coffee -b http://localhost:2403 -u *adminUserName* -p *adminPassword* import games/v4/*
```

In Windows, the shell won't let you import all the games at once. You'll have to do one at a time like this:

```
coffee tools/command_db.coffee -b http://localhost:2403 -u *adminUserName* -p *adminPassword* import games/v4/animal_train_v4.json
```

Or you can use a for loop to load a whole directory like this:

'''
for %f in (games\v4\*) do coffee tools/command_db.coffee -b http://localhost:2403 -u *adminUserName* -p *adminPassword* import %f
'''

## Test

To test RedWire, you just need to access [http://localhost:2403/tests/index.html](http://localhost:2403/tests/index.html) from your browser (change the port as necessary).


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