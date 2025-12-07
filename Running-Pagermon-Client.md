## Pagermon Client
Before running Pagermon Client you have to configure it to send the decoded info to the pagermon server.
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
       * `http://127.0.0.1:3000` or `localhost:3000` or `https://www.pagercom.com` (if using default URL port) or `https://www.pagermon.com:3000` (if using port forwarding)
   * Set an identifier. When logged in to the Server (or the _Hide Source_ setting is not enabled) this will be the identifier of the source of the decoded messages
   * If you haven't already, update your reader.sh file accordingly and save 
     * See [Reader.sh settings](https://github.com/bullseye555/pagermon/wiki/Running-Pagermon-Client#readersh-settings)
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