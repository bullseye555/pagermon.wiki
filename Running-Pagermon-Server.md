
So Pagermon can run 2 ways:

* Stand Alone - Run manually using node
This will run the program and output logs to screen(console) -  (mostly for development)
* PM2 - Run Automatically sing Pm2. 
This will also restart Pagermon instance if it crashes - (mostly for production)


## Stand Alone

Type the following into the Terminal:
```
node app.js
```

Pagermon will now run and output access and error logs to console screen

## PM2

1) Type the following into the Terminal:
```
pm2 start process.json
```

2) To start on boot, let pm2 handle it:
```
    pm2 startup
    pm2 save
```
3) You probably want to rotate logs, too:
```
    $ pm2 install pm2-logrotate
    $ sudo pm2 logrotate -u user
```