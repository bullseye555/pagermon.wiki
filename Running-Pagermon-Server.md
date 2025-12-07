Pagermon can run 2 ways:

* Stand Alone - Run manually using node
This will run the program and output logs to screen(console) -  (mostly for development)
* PM2 - Run Automatically sing Pm2. 
This will also restart Pagermon instance if it crashes - (mostly for production)


## Stand Alone
1. Navigate to the Server folder
```
cd ~/pagermon/server/
```

2. Type the following into the Terminal:
```
node app.js
```

Pagermon will now run and output access and error logs to console screen

## PM2
> [!NOTE]
> Make sure _process.json_ has been updated correctly

1. Navigate to the Server folder
```
cd ~/pagermon/server/
```

3. Start process.json
```
pm2 start process.json
```

3. Save the PM2 config
```
pm2 save
```

4. Set PM2 to run at startup
```
sudo pm2 startup
```

> [!NOTE] 
> You may also want to setup Log rotation for PM2, too - this step is optional
5. Install PM2 Logrotae
```
pm2 install pm2-logrotate &&\
sudo pm2 logrotate -u user
```
6. Save the PM2 config
```
pm2 save
```
7. Login to the website
   * If you have a web browser on the device you're running Pagermon from, you can use `localhost:3000` or use `ifconfig` in the terminal to identify the IP address, and use the IP address in place of _localhost_ (eg: `192.168.1.100:3000`)
   * The default credentials are username: `admin` with password: `changeme`
9. Go to the Admin panel and update the admin password (or create yourself a new account!)
10. You will also need to generate at least 1 API Key for use in the Client (regardless of where the client is hosted). _Make sure you **save** in the bottom right corner when you update!_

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
