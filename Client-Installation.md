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
> [!WARNING]
> Only follow these steps if you are **_not_** installing the Server on the device running the client. 
> If you have installed the Server, go to the [Running Pagermon Client](https://github.com/bullseye555/pagermon/wiki/Running-Pagermon-Client) guide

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