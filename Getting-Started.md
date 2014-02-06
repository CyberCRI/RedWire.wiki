


## Prerequisites

* [Node.js](http://nodejs.org/)

* [NPM](https://npmjs.org/)

* Global installation of CoffeeScript:
```
 sudo npm install -g coffee-script
```

## Getting the code

The branch that currently contains the last, fully-working version is the dev branch. To get a local copy of the repository in a folder named _RedWireFolderName_, type:
```
 git clone -b dev https://github.com/CyberCRI/RedWire.git RedWireFolderName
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

## DB initialization

### 1 - in your browser, go to 
```
http://localhost:2403/dashboard/users/data/
```
### 2 - create an admin user

### 3 - in your console, go to client folder

### 4 - type
```
tools/reset_db.coffee http://localhost:2403 *adminUserName* *adminPassword* games
```


## Test

To test RedWire, you just need to access *http://localhost:2403* from your browser.