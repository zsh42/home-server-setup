# Home Server

A Docker-based home server setup with FlexGet and qBittorrent for automated downloading and torrent management.

## Services

* **FlexGet**: Automated downloading and RSS management
* **qBittorrent**: BitTorrent client with web interface
* **Jellyfin**: Media server for streaming movies and TV shows

## Quick Start

### 1. Start the Services

```bash
npm run dc:up
```

This command will start FlexGet, qBittorrent, and Jellyfin containers in detached mode.

### 2. Get qBittorrent Password

The qBittorrent container generates a temporary password on first startup. To retrieve it:

```bash
docker logs qbittorrent
```

Look for a line similar to:

```
The WebUI administrator username is: admin
The WebUI administrator password is: [GENERATED_PASSWORD]
```

### 3. Set FlexGet Web Password

Access the FlexGet container and set a web interface password:

```bash
docker exec -it flexget flexget web passwd <your_strong_password>
```

Replace `<your_strong_password>` with a secure password of your choice.

### 4. Configure Integration

You have two options for integrating FlexGet with qBittorrent:

#### Option A: Use qBittorrent's Generated Password

1. Access FlexGet web interface at http://localhost:5050
2. Login with the password you set in step 3
3. Configure qBittorrent plugin with:
   - Host: `qbittorrent:8080` (container name)
   - Username: `admin`

   - Password: [the generated password from step 2]

#### Option B: Set Custom qBittorrent Password

1. Access qBittorrent web interface at http://localhost:8080
2. Login with `admin` and the generated password
3. Go to Tools → Options → Web UI
4. Set a custom password
5. Configure FlexGet to use this custom password

## Access Points

* **FlexGet Web UI**: http://localhost:5050
* **qBittorrent Web UI**: http://localhost:8080
* **Jellyfin Web UI**: http://localhost:8096

## Directory Structure

```
├── docker-compose.yml     # Docker services configuration
├── package.json          # NPM scripts
├── downloads/            # Shared download directory
│   ├── movies/          # Movie downloads
│   └── series/          # TV series downloads
│       ├── Anime/       # Anime series
│       └── TV/          # Regular TV series
├── flexget/
│   └── config/          # FlexGet configuration
│       └── config.yml   # FlexGet main config
├── qbittorrent/         # qBittorrent configuration
│   └── qBittorrent.conf # qBittorrent settings
└── jellyfin/            # Jellyfin configuration
    ├── config/          # Jellyfin config files
    └── cache/           # Jellyfin cache directory
```

## Configuration

### FlexGet Configuration

Edit `flexget/config/config.yml` to configure your RSS feeds and download rules.

### qBittorrent Configuration

The qBittorrent configuration is stored in `qbittorrent/qBittorrent.conf` and is automatically managed by the container.

### Jellyfin Configuration

Jellyfin will create its configuration files in `jellyfin/config/` on first startup. The media library is mapped to the `downloads/` directory, so your movies and series will be automatically available.

## Useful Commands

```bash
# Start services
npm run dc:up

# Stop services
docker-compose -p "home-server" down

# View logs
docker logs flexget
docker logs qbittorrent
docker logs jellyfin

# Access FlexGet container shell
docker exec -it flexget bash

# Access qBittorrent container shell
docker exec -it qbittorrent bash

# Access Jellyfin container shell
docker exec -it jellyfin bash

# Restart services
docker-compose -p "home-server" restart
```

## Environment Variables

All containers use the following environment variables:
* `PUID=1000` - User ID for file permissions
* `PGID=1000` - Group ID for file permissions
* `TZ=Etc/UTC` - Timezone setting

You can modify these in `docker-compose.yml` if needed.

## Ports

* FlexGet: `5050`
* qBittorrent Web UI: `8080`
* qBittorrent Torrenting: `6881` (TCP/UDP)
* Jellyfin: `8096`

## Troubleshooting

### Can't access web interfaces

* Ensure containers are running: `docker ps`
* Check if ports are available: `netstat -tlnp | grep :5050`

### Permission issues with downloads

* Check PUID/PGID settings in docker-compose.yml
* Ensure the downloads directory has proper permissions

### FlexGet web interface issues

* Reset web password: `docker exec -it flexget flexget web passwd <new_password>`
* Check FlexGet logs: `docker logs flexget`

### qBittorrent password issues

* Check logs for generated password: `docker logs qbittorrent | grep password`
* Reset to default by removing config and restarting container
