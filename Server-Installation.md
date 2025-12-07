## Prerequisites

These programs/libraries are required for Pagermon Server to work

* [nodejs](https://nodejs.org/) - JavaScript Programming Language
* [npm](https://www.npmjs.com/) - JavaScript Package Manager
* [PM2](http://pm2.keymetrics.io/) - Advanced Node.js Process Manager
* [sqlite3](www.sqlite.org) - Flat File Database Engine
* [Git Client](https://git-scm.com/) - Github.com client for getting source code
* Terminal Editor eg. Nano or Vi/Vim

### Recommended

* [nginx](https://www.nginx.com/) or [Apache](https://httpd.apache.org/) or some kind of reverse proxy for SSL offloading

## Installing Prerequisites

1) Install [nvm (Node Version Manager)](https://github.com/creationix/nvm#installation) and follow instructions on that page to install the latest "lts" release of Node
2) Run the following commands from Terminal:
``` 
    sudo apt-get install sqlite3 git vim
    npm install npm@latest -g
    npm install pm2@latest -g
```

## Installing Pagermon Server

1) Clone the Pagermon repo from https://github.com/pagermon/pagermon
```
git clone https://github.com/pagermon/pagermon.git
```
2) Move into the Pagermon directory
```
cd pagermon/
```
3) Copy process-default.json to process.json
```
cp server/process-default.json server/process.json
````
4) Use your fave editor to edit process.json to suit your environment
```
vi server/process.json` or `nano server/process.json
```
5) Move into Pagermon Server directory
```
cd server
```
6) Install required node libraries
```
npm install
```
7) Set node environment to production
```
export NODE_ENV=production
```