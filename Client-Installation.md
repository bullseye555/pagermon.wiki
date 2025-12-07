# Prerequisites
An SDR is required to read the messages being broadcast - RTL-SDR is recommended and [this page](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/) lists official sites and resellers.
Noolec is another good brand

These programs/libraries are required for Pagermon Client to work

* [RTL-SDR](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/) - RTL-SDR tools/libraries to access RTL-SDR dongle
* [nodejs](https://nodejs.org/) - JavaScript Programming Language **(Only if installing separate from server)** 
* [npm](https://www.npmjs.com/) - Javascript Package Manager **(Only if installing separate from server)**
* [Git Client](https://git-scm.com/) - Github.com client for getting source code **(Only if installing separate from server)**
* [multimon-ng](https://github.com/EliasOenal/multimon-ng) - Does the actual pager decoding

# Installing Pagermon Client
## Pagermon Client Prequisites
If you are not installing the Server on the device running the client, follow these steps. Otherwise, jump to the [Pagermon Client]() guide

> [!NOTE]
> This guide assumes a clean installation. This does not factor in any existing versions of applications you have installed, and you should be aware of any potential version clashes that may break other applications you have by installing Pagermon

1. Update the installed applications
```
sudo apt-get update &&\
sudo apt-get upgrade &&\
sudo apt update &&\
sudo apt upgrade 
```
2. Install NVM
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

3. Install NodeJS
Note: Updates to NodeJS and 
```
sudo curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - &&\
sudo apt-get install -y nodejs
```
4. Install Git
```
sudo apt-get install git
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

## Pagermon Client
1. Copy default.json to config.json
```
cd ~/pagermon/client/ &&\
cp config/default.json config/config.json 
```
2. Edit config.json with your favorite editor.
   * Update the default API Key with the API created during the Server setup. If you don't have one, go to the Settings page of the Server and create an API key. _Make sure you save!_
   * Set the hostname (`localhost` or a URL).
     * URLs such as `www.github.com` as acceptable here, as well as `localhost`, a computer name, or IP address
     * Be sure to use HTTP / HTPPS as appropriate and include the port number as needed
       * `http://127.0.0.1:3000` or `localhost:3000` or `https://www.pagercom.com` (if using default URL port) or `https://www.pagermon.com:3000' (if using port forwarding)
   * Set an identifier. When logged in to the Server (or the _Hide Source_ setting is not enabled) this will be the identifier of the source of the decoded messages
   * If you haven't already, update your reader.sh file accordingly and save 
     * See [Reader.sh settings]()
3. Install the Client NPM dependencies
```
npm install -e NODE_OPTIONS='--max-old-space-size=2048'
```

> [!CAUTION] 
> This NPM Audit Fix (step 4) is _**OPTIONAL**_. If you do a clean install and find dependency errors, repeat this clean-install process but do NOT complete this step
> A clean install of Linux may be required to fully clear any installed dependencies (or do some Google-fu to find out how to remove the installed nodes)
4. Audit & and fix most NPM issues
```
sudo npm audit fix
```

5. Navigate to the Client folder
```
cd ~/pagermon/client/
```

6. Start reader.sh
```
pm2 start reader.sh
```

7. Save the PM2 config
```
pm2 save
```

8. Set PM2 to run at startup
```
sudo pm2 startup
```

## Reader.sh settings
This is what the call that runs the reader looks like
```
rtl_fm -d 0 -E dc -F 0 -A fast -f 148.5875M -s22050 - | multimon-ng -q -b1 -c -a POCSAG512 -f alpha -t raw /dev/stdin | node reader.js
```
### RTL_FM
`rtl_fm -d 0 -E dc -F 0 -A fast -f 148.5875M -s22050 -` runs rtl_fm

`-d 0` change this to your rtl_device number using rtl_test. If you only have one device, it _can_ be removed

`-f 148.5875M` change this to the frequency you are decoding

[This page](https://gist.github.com/cannikin/a47cda830eb0965a4c06) shows the other RTL_FM options available

### multimon-ng
For more detail on multimon-ng options, use `multimon-ng -h` in your terminal

`multimon-ng -q -b1 -c -a POCSAG512 -f alpha -t raw` takes the raw output from rtl_fm and decodes it before sending it to _reader.js_

Use `-a` to add different modulation types. eg: `-a POCSAG512 -a POCSAG1200 -a POCSAG2400` to decode POGSAG512, 1200, and 2400

# Set PM2 to run at start up
Using the `sudo pm2 startup` may not correctly set PM2 to start, so if you find that it's not auto-starting after a restart, run it without `sudo`
1. Run
```
pm2 startup
```

3. Once this is run, it may give you a script that looks a bit like this that you need to run
```
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u pi --hp /home/pi
```

The _pi_ will be replaced with your login username for Linux
3. Copy it, and then run it





