## Pagermon Client
Before running Pagermon Client you have to configure it to send the decoded info to the pagermon server.
1. Copy default.json to config.json
```
cd ~/pagermon/client/ &&\
cp config/default.json config/config.json 
```
2. Edit config.json with your favorite editor.
  * See [config.json settings](https://github.com/bullseye555/pagermon/wiki/Running-Pagermon-Client#configjson-settings) for more details
2a. If you haven't already, update your reader.sh file accordingly and save 
   * See [Reader.sh settings](https://github.com/bullseye555/pagermon/wiki/Running-Pagermon-Client#readersh-settings) for more details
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

## Config.json settings
The default `config.json` looks like this:
```
{
  "apikey": "changeme",
  "hostname": "http://127.0.0.1:3000",
  "identifier": "TEST",
  "sendFunctionCode": false,
  "useTimestamp": true,
  "EAS": {
    "excludeEvents": [],
    "includeFIPS": [],
    "addressAddType": true
  }
}
```
### General config.json options
**apikey:**  
  * This is the API key generated on the Pagermon Server http://serverip/admin/settings

**hostname:** 
  * The host name or IP of the Pagermon server. If you run Pagermon Server and Client on same device then you can put this as `http://127.0.0.1:3000` or `localhost:3000`. URLs such as `www.pagermon.com` are acceptable here as well
  * Be sure to use HTTP / HTPPS as appropriate and include the port number as needed
  * Valid options include: 
    * `http://127.0.0.1:3000`
    * `localhost:3000` 
    * `https://www.pagermon.com` (if using default URL port) 
    * `https://www.pagermon.com:3000` (if using port forwarding)

**identifier:** 
  * This will show up in the source column on the server web page good for when you have multiple sources and want to know which one the pager message is coming from

**sendFunctionCode:** 
  * This will append the function code to the address of the message.
  * Valid options are **true** or **false**

**useTimestamp:** 
  * This will use the time in the message.
  * Valid options are **true** or **false**

#### EAS Options
**excludeEvents:** 
  * Allows a list of [Events](https://github.com/MaxwellDPS/jsame#event-codes) to exclude. 
  * EG `["RWT","RMT","SVA"]`

**includeFIPS:** 
  * Allows you to filter on a list of FIPS to alert on.
  * EG `["031109", "031000"]`

**addressAddType:** 
  * Will append the event code to the address so `KOAX-WXR` would become KOAX-WXR-W for `ZCZC-WXR-TOR-031109+0015-3650000-KOAX/NWS -`
  * Valid options are **true** or **false**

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

`multimon-ng -q -b1 -c -a POCSAG512 -f alpha -t raw /dev/stdin` takes the raw output from rtl_fm and decodes it before sending it to _reader.js_

##### POCSAG
  Single POCSAG
> multimon-ng -q -b1 -c -a POCSAG512 -f alpha -t raw /dev/stdin

  Multiple POCSAG
> multimon-ng -q -b1 -c -a POCSAG1200 -a POCSAG2400 -a POCSAG512 -f alpha -t raw /dev/stdin

##### FLEX
>  multimon-ng -a FLEX -t raw /dev/stdin

##### EAS
> multimon-ng -a EAS -t raw /dev/stdin

## Set PM2 to run at start up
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

# Debugging tips
If you're finding there are no messages being sent to Pagermon, you can run the first part of the _reader_ call to show what's being decoded
```
rtl_fm -d 0 -E dc -F 0 -A fast -f 148.5875M -s22050 - | multimon-ng -q -b1 -c -a POCSAG512 -f alpha -t raw /dev/stdin
```
Running this from terminal (after making sure you **stop** the PM2 reader) will show what is being decoded by multimon-ng

You can also review the log at `/home/pi/.pm2/logs/reader-error.log` (where _pi_ is your user)
Just be aware that this log may be cleared, so be sure to review it **before** restarting the Reader

`/home/pi/.pm2/logs/reader-out.log` is another good log, this will show what is being decoded
> [!NOTE]
> The two logs above are only from when the reader is triggered using PM2. Triggering the reader in any other way won't populate these logs