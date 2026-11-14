# g33kphr33k – musicgrabber

This is a [Docker](/wiki/docker.md) container for the [MusicGrabber](/wiki/musicgrabber.md) music
downloader.
The image and installation documentation are provided by
[g33kphr33k](https://hub.docker.com/r/g33kphr33k/musicgrabber).

## Setup

Create the files `rebuild.sh` and `docker-compose.yml` in the same directory.
Change the settings according to your needs and run `./rebuild.sh` afterward.
The web interface is available at `http://<server-ip>:38274`.

### Environment-variables

Set the following variables in the `environment:` section of the docker-compose file.

| Name | Usage | Default |
| ---- | ----- | ------- |
| `MUSIC_DIR` | Directory for downloaded music inside the container | `/music` |
| `DB_PATH` | Database path inside the container | `/data/music_grabber.db` |
| `ENABLE_MUSICBRAINZ` | Enable MusicBrainz metadata integration | `true` |
| `PUID` | User ID for file ownership (optional) | `0` |
| `PGID` | Group ID for file ownership (optional) | `0` |

### Volumes

Set the following volumes in the `volumes:` section of the docker-compose file.

| Outside mount/volume name | Container mount | Description |
| ------------------------- | --------------- | ----------- |
| `musicgrabber_data` | `/data` | Persistent configuration and database |
| `media_music` | `/music` | Downloaded music files |

### Ports

Set the following ports in the `ports:` section.

| Container Port | Recommended outside port | Protocol | Description |
| -------------- | ------------------------ | -------- | ----------- |
| `8080` | `38274` | TCP | WebUI |

### rebuild.sh

```sh
#!/bin/sh
docker compose down
docker compose pull
docker compose up -d
```

### docker-compose.yml

```yml
services:
  music-grabber:
    image: g33kphr33k/musicgrabber:latest
    container_name: music-grabber
    restart: unless-stopped
    shm_size: '2gb'
    ports:
      - '38274:8080'
    volumes:
      - musicgrabber_data:/data
      - media_music:/music
    environment:
      - MUSIC_DIR=/music
      - DB_PATH=/data/music_grabber.db
      - ENABLE_MUSICBRAINZ=true

volumes:
  musicgrabber_data:
  media_music:
```
