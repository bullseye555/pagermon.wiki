# Docker build

You can use image already built for you or you can build it yourself:

## Prebuilt 
``` bash
# For PC
docker build -t pagermon/pagermon .

# For Raspberry Pi
docker build -t pagermon/pagermon:latest-armhf -f Dockerfile.armhf .
```

## Manual Build

``` bash
docker create \
  --name=pagermon \
  -e APP_NAME=pagermon \
  -p 3000:3000 \
  -e TZ=Europe/London \
  -v </path/to/config-mount>:/config \
  --restart unless-stopped \
  pagermon/pagermon:<VERSION>
docker start pagermon
```

### docker-compose

``` yaml
version: "2"
services:
  pagermon:
    #build: ./server # To build localy
    image: pagermon/pagermon:<VERSION>
    container_name: pagermon
    environment:
      - APP_NAME=pagermon
      - PUID=1000 # Not required since node user inside docker has UID 1000
      - PGID=1000 # Not required since node user inside docker has GID 1000
      - TZ=Europe/London
    ports:
      - "3000:3000"
    volumes:
      - </path/to/config-mount>:/config
    restart: unless-stopped
```

Then run:

``` bash
# Building with compose file
docker-compose build

# Running from compose file in foreground
docker-compose up

# Running from compose file in background
docker-compose up -d
```

# Parameters

|Parameter|Function|
|:-------:|:-------|
| `-e APP_NAME=<name>` | Application name |
| `-e HOSTNAME=<hostname>` | Hostname |
| `-e USE_COOKIE_HOST=true` | Use cookie host. |
| `-e NO_CHOWN=true`| Disable fixing permissions. |
| `-e PUID=1000` | for UserID |
| `-e PGID=1000` | for GroupID |
| `-e SKIP_APP=true` | Don't start app, useful for development. |
| `-e TZ=Europe/London` | Specify a timezone to use eg. Europe/London. |
| `-v <path>:/config` | Mount config diretory, so config persist during container restarts (option 1) |
| `-v <volumename>:/config` | Create named volume for config diretory, so config persist during container restarts (option 2)|
| `-v /config` | Create unnamed volume for config diretory, so config persist during container restarts (option 3)|
| `-p 3000:3000` | Expose container port |

**Note:**

- Configuration is stored in `/config` inside container and it is owned by *node* user with UID/GID 1000. To fix config directory ownership use `-e PUID=<UID>` and `-e PGID=<GID>`. (Here are database and config file stored)
- The local port `3000` will be forwarded to the docker container to port `3000` (by `-p 3000:3000`)
- In case you would like to follow the logfile, run `docker logs -f pagermon` (by `--name pagermon`)
- To shutdown and remove the container (if using compose), run `docker-compose down`
- If you make changes to the app for testing, you will need to re-build the image, run `docker-compose down && docker-compose up --build`
- To run on *Raspberry Pi* use **armhf** variant (add `-armhf` at the end of version), but **be aware** that OracleDB does not work there.

See [additional parameters](https://github.com/SloCompTech/docker-baseimage).

**Tip:** You probably want to setup docker log rotation before, more can be found [here](https://success.docker.com/article/how-to-setup-log-rotation-post-installation).