### Prerequisites

* [Node.js](http://nodejs.org/)

* [NPM](https://npmjs.org/)

* Install the node modules by running `npm install` within the `platform` folder

* Global installation of CoffeeScript : `sudo npm install -g coffee-script`

### Build

CoffeeScript includes a simple build system called [Cake](http://coffeescript.org/#cake). It allows you to (from the `platform` folder) :
* Compile the CoffeeScript files into JavaScript : `cake build`
* Watch CoffeeScript files and compile them every time they are edited : `cake watch`

If you can't run cake, make sure you have correctly setup your **global** (`-g`) installation of CoffeeScript.

### Run

At the time of writing, the application is client-side only. Which means all you have to do then is deploy your compiled version on a web server, and browse to `../platform/site/`