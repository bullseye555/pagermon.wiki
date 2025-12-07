## Prerequisites

These programs/libraries are required for Pagermon Server to work - these will be installed as part of the guide below

* [nodejs](https://nodejs.org/) - JavaScript Programming Language
* [npm](https://www.npmjs.com/) - JavaScript Package Manager
* [PM2](http://pm2.keymetrics.io/) - Advanced Node.js Process Manager
* [sqlite3](www.sqlite.org) - Flat File Database Engine
* [Git Client](https://git-scm.com/) - Github.com client for getting source code
* Terminal Editor eg. Nano or Vi/Vim - this guide will reference Nano, which is pre-installed

## PagerMon Server install 
> [!NOTE]
> This guide assumes a clean installation. This does not factor in any existing versions of applications you have installed, and you should be aware of any potential version clashes that may break other applications you have by installing Pagermon

1. Update installed applications
```
sudo apt-get update &&\
sudo apt-get upgrade &&\
sudo apt update &&\
sudo apt upgrade 
```

2. Install NVM
> [!NOTE] 
> As at the time of this guide, the current version was v0.40.3 and the installation of that version is noted below
> Goto [nvm (Node Version Manager)](https://github.com/creationix/nvm#installation) and follow instructions on that page to install the latest "lts" release of Node
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

3. Install NodeJS
```
sudo curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - &&\
sudo apt-get install -y nodejs
```

4. Install SQLite3 and Git
```
sudo apt-get install sqlite3@latest git
```

5. Using NPM, install the latest NPM and PM2
```
sudo npm install npm@latest -g &&\
sudo npm install pm2@latest -g
```

6. Clone PagerMon from Git
```
cd ~ &&\
git clone https://github.com/pagermon/pagermon.git
```

7. Navigate to the Pagermon Server folder, and install node-pre-gyp
```
cd ~/pagermon/server &&\
sudo npm install -g node-pre-gyp
```
You may get a warning around **packages looking for funding**, this can be ignored and move onto the next step

> [!CAUTION] 
> Steps 8 and 9 are _optional_. They are added here because the author of this guide had some issues with some of the nodes not installing correctly, and this helped resolve the issue
> The author suggest skipping these two steps, and only returning to here if the node installation has errors or running the Server fails due to missing files
8. Whilst in /pagermon/server directory delete the node_modules folder if present and copy in the contents of node_modules_SERVER.tar.gz (after extracting from the archive)
```
rm -r node_modules
```

9. Copy the Node Modules files from the utilities repo
  * Copy the file from GitHub, rename and extract, then delete the zip file
```
wget https://github.com/bullseye555/pagermon/raw/refs/heads/master/node_modules_SERVER.tar.gz &&\
mv node_modules_SERVER.tar.gz node_modules.tar.gz &&\
tar -xvzf node_modules.tar.gz &&\
rm node_modules.tar.gz
```

> [!NOTE] 
> If you are doing a re-install and have any other customisations for the Server, now is the time to add them
10. Create and edit the **Process.json** file.
   * Create a copy of the default file  
```
cp $HOME/pagermon/server/process-default.json $HOME/pagermon/server/process.json
```

   * Open the file using your favourite editor - for the purposes of this guide we will use nano.
```
nano $HOME/pagermon/server/process.json
```
> [!CAUTION] 
> In the below step, replace $USER with the username
> E.G.: "/home/pi/pagermon/server"
   * Edit line 3 to match your environment.
```
"cwd"              : "/home/$USER/pagermon/server",
```

   * Edit Line 22 to your domain name (if desired) [**WARNING** See the NOTE and CAUTION below about adding a hostname]
```
"HOSTNAME": "pagermonhome.local",
```
   * Save the file by using the hotkey CTRL-O, close the file by pressing CTRL-X.

> [!NOTE] 
> Adding a Hostname can cause an issue where you will be unable to log in to the web server. If this occurs, return to this file and change the line to read
>
> `"HOSTNAME": "",`
> 
> One completed, you will need to restart the server using `PM2 RESTART PAGERMON`

> [!CAUTION] 
> This fix MAY NOT WORK and you may still not be able to log in. If this occurs, you will need to remove Pagermon and start again.
> 
> Make sure you have copied any customisations you want to keep
> 
> `cd ~ && sudo rm -r pagermon`
> 
> Then return to step 6 above and repeat, but **_do NOT_** add a Hostname

11. Perform the Install of the NPM dependencies
```
sudo npm install -e NODE_OPTIONS='--max-old-space-size=2048'
```

> [!CAUTION] 
> This NPM Audit Fix (step 12) is _**OPTIONAL**_. If you do a clean install and find dependency errors, repeat this clean-install process but do NOT complete this step
> A clean install of Linux may be required to fully clear any installed dependencies (or do some Google-fu to find out how to remove the installed nodes)
12. Audit & and fix most NPM issues
```
sudo npm audit fix
```

13. Finalise and set the node as Production (Live)
```
export NODE_ENV=production
```