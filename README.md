[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/default-green.png)](https://www.buymeacoffee.com/agarbato)

# UniCloud – A web UI for Unison and a smart file synchronizer :-)

<img src="./docs/screenshots/homepage.jpg" width="90%" height="90%"/>

This started as a personal project some time ago, but I eventually decided to make it public. I've been using [Unison](https://www.cis.upenn.edu/~bcpierce/unison/) for a long time to keep folders synchronized across different computers.
I decided to create this project to add a web interface to Unison, monitor synchronization activity, and make it easier to add new replicas of my files and run Unison in Docker.
This way, whenever I have a spare computer where I can run Docker, I can simply add another replica of my important files.
UniCloud provides an automatic way to manage clients through a registration process, along with a convenient overview of synchronization events and status.
Clients can synchronize either from a central server or from a local replica to save bandwidth.
This was one of my first Python projects, and I have little to no experience with HTML, CSS, or graphic design. I'd be happy if someone wanted to contribute to redesigning the interface using Bootstrap.

# Live Demo

Live demo [here](https://unicloud-demo.garbatex.cc/)

`User: demo`  
`Password: _uniclouddemo2022`

# Features

- You host it, build it, and run it!
- A fast and simple way to add replicas using Docker.
- Central API server to register clients, record logs, and manage shares.
- Bidirectional synchronization thanks to [Unison](https://www.cis.upenn.edu/~bcpierce/unison/).
- Synchronization from local replica servers to save bandwidth.
- Synchronization event logs, filterable by status, changes, etc.
- Simple file manager to browse your files.
- Synchronization threshold warnings.
- Low memory usage and a small image footprint, thanks to [Alpine Linux](https://alpinelinux.org/).
- Home Assistant integration.

# Quick Start

Follow the instructions below or check the `examples` folder, where you can find some ready-to-use Docker Compose files.

**Please read the volume persistence requirements:**

- **The application requires persistent volumes to work properly. Check the Docker Compose examples and the volume documentation below for more details.**
- **Do not set `USER_UID` to 0 (root). The application does not support running as root.**
- Make sure your user has permission to access the Docker socket. On Linux, you can add your user to the Docker group:

  ```bash
  sudo usermod -a -G docker <your_username>
  ```

- **Make sure the default user ID (1000) exists on your system and has read/write permissions on the persistent volumes. If not, change the `USER_UID` environment variable in your `docker-compose.yml`.**

  On Linux, run `id` to check your user ID.

Before getting started, you may want to test the application locally using [Docker Compose](https://docs.docker.com/compose/).

Simply run:

```bash
docker-compose up -d
```

Docker will pull the image from Docker Hub and start the application.
Open your browser at [http://127.0.0.1:5001/](http://127.0.0.1:5001/) and log in using the credentials specified in your Docker Compose file.
Wait a few seconds and the application should be up and running.
On the homepage, you will see that there are no registered clients and no shares defined.

**Before you can start synchronizing, two mandatory steps are required:**

- Activate the client from the [Clients](http://127.0.0.1:5001/clients) page.
- Create your first share and name it `share1` from the [Shares](http://127.0.0.1:5001/shares/mgt) management page.

**The share name must match the one defined in Docker Compose using the `SERVER_SHARE` environment variable. `SERVER_SHARE` is not a server path; it must be the name of a share defined on the server.**

The client will keep restarting until registration is completed and the share is defined. Check the Docker Compose logs for troubleshooting.
When you activate a client, its public SSH key is automatically added to `authorized_keys`, allowing Unison to synchronize over SSH.
Follow the messages on the homepage to complete all the required steps.

<img src="./docs/screenshots/homepage-events.jpg" width="50%" height="50%"/>

If you want to start from scratch, simply run:

```bash
./local_tests/cleanup.sh docker-compose up -d
```

# Troubleshooting

The startup process writes its output to standard output. Run:

```bash
docker-compose logs
```

to find useful information.

Some suggestions:

- Don't switch roles between client and server, as this could lead to a misconfigured installation.
- Try starting fresh by deleting the data folder to recreate the initial configuration. **Be aware that this will remove the persisted configuration and data stored there.**
- Don't try to reinvent the wheel. Check the `examples` folder for working Docker Compose files.
- If your client cannot synchronize, make sure SSH is running. A clear message will inform you if the connection fails. On the server, check `/data/log` for SSH debug logs and other information.
- Windows WSL clients are known to have some issues with SSH. Check older issues in the repository.

If you need help, create an issue and provide the relevant logs and Docker Compose configuration. I'll be happy to help.
Please remove passwords, API tokens, private keys, and other sensitive information before sharing logs or configuration files.

# Server, Client and Replica Server

To run UniCloud, you need at least one server and one client.
The server manages shared folders and acts as the central API server, handling client registration and synchronization events.
Synchronization is performed by Unison over SSH.
Since Unison supports bidirectional synchronization, UniCloud also provides a third role: the *replica server*.
A replica server is essentially a regular client that also runs an SSH server, allowing other clients to synchronize with it.
Once a client is registered, its public SSH key is stored on the central server and propagated to all replica servers. This allows clients to connect to any configured replica server.
A typical use case for a replica server is when your central server is hosted remotely and you have multiple clients on your local network.
Instead of uploading or downloading the same data multiple times over the internet, you can run a local server (always on) and let occasional clients synchronize with it.
This is particularly useful when synchronizing large amounts of data.

# Environment Variables

The following table lists the available environment variables and their default values.

| Name | Default | Scope | Description |
|---|---|---|---|
| `TZ` | `Europe/Rome` | Client / Replica Server / Server | Timezone |
| `SERVER_UI_USERNAME` | `admin` | Server | Web UI Basic Auth username |
| `SERVER_UI_PASSWORD` | None | Server | Web UI Basic Auth password |
| `SHARES_PATH` | `/shares` | Server | Root folder for server shares |
| `FILEMANAGER_ROOT` | `/shares` | Server | Root folder for the file manager |
| `MAX_LOG_EVENTS` | `5000` | Server | Maximum number of synchronization events to keep |
| `HOME_ASSISTANT` | `False` | Server | Enable Home Assistant integration |
| `HOME_ASSISTANT_URL` | None | Server | Home Assistant URL |
| `HOME_ASSISTANT_PUSH_INTERVAL` | `60` | Server | Home Assistant update interval in seconds |
| `HOME_ASSISTANT_TOKEN` | None | Server | Home Assistant Long-Lived Access Token |
| `CLIENT_HOSTNAME` | Container hostname | Client / Replica Server | Client hostname (see notes below) |
| `CLIENT_DEST` | `/data/share` | Client / Replica Server | Destination path for synchronized files |
| `SERVER_HOSTNAME` | None | Client / Replica Server | Central server hostname (see replica configuration below) |
| `SERVER_PORT` | `22` | Client / Replica Server | SSH port used to connect to the server |
| `SERVER_SHARE` | None | Client / Replica Server | Server share name (not a path!) |
| `REPLICA_SERVER_HOSTNAME` | None | Client | Replica server hostname. When set, it overrides `SERVER_HOSTNAME` as the SSH synchronization target |
| `REPLICA_SERVER_SOURCE` | `/data/share` | Client | Source path on the replica server |
| `API_HOSTNAME` | `SERVER_HOSTNAME` | Client / Replica Server | API hostname. Defaults to the effective `SERVER_HOSTNAME` |
| `API_PROTOCOL` | `http` | Client / Replica Server | API protocol: `http` or `https` |
| `API_PORT` | Not set | Client / Replica Server | API port |
| `SHARE_IGNORE` | `.unison` | Client / Replica Server | Files and folders to ignore, e.g. `.git`, `.idea`, `.DS_Store` |
| `UNISON_PARAMS` | None | Client / Replica Server | Additional Unison profile parameters, e.g. `owner=false`, `perms=0`, `dontchmod=true` |
| `SYNC_INTERVAL` | `300` | Client / Replica Server | Synchronization interval in seconds |
| `ROLE` | `client` | Client / Replica Server / Server | Application role: `client`, `server`, or `replica_server` |
| `USER` | `unicloud` | Client / Replica Server / Server | Username used to run the application |
| `USER_UID` | `1000` | Client / Replica Server / Server | User ID used to run the application |
| `USER_GIDS` | None | Client / Replica Server / Server | Additional group IDs for the user, comma-separated (e.g. `33,14`) |

### Notes about hostnames

`SERVER_HOSTNAME` normally points to the central server.

When `REPLICA_SERVER_HOSTNAME` is configured, its value takes precedence over `SERVER_HOSTNAME` and becomes the effective SSH synchronization target.

`API_HOSTNAME` defaults to the effective `SERVER_HOSTNAME`. If you want API requests to continue going to the central server while synchronization takes place through a local replica, explicitly set `API_HOSTNAME` to the central server hostname.

# Volumes and Persistence

Make sure the default user ID (`1000`) exists on your system and has read/write permissions on the persistent volumes. If necessary, change the `USER_UID` environment variable in your Docker Compose file.
On Linux, run `id` to check your user ID.

## Client

The client requires two volumes: one for its configuration and Unison profiles/database files, and another for the actual share folder to synchronize.

- **`/data`** – Unison and system configuration.
- **`/data/share`** – Synchronization volume (can be changed using the `CLIENT_DEST` environment variable).

## Server

The server also requires two volumes:

- **`/data`** – Unison and system configuration.
- **`/shares`** – Root folder for server shares.

It's best to use a single volume for the shares root folder and then configure individual shares as subfolders.

```text
/shares
├── share1
└── share2
```

The shares root folder can be changed using the `SHARES_PATH` environment variable.
You can also mount additional volumes on the server and configure them as shares using different paths. Just remember to configure `USER_UID` correctly so that the application can access the files.
The shares root folder is also used as the file manager's root directory. Shares mounted outside this path won't be accessible through the file manager.

# Sync

If you have never used Unison, you should first take a look at the [Unison documentation](https://www.cis.upenn.edu/~bcpierce/unison/download/releases/stable/unison-manual.html) to better understand how it works and why it can be a better choice than other synchronization tools.
Unison has been around since 1998 and is still actively maintained.
When you add a large share, Unison first needs to index all your files. The first synchronization may take a while, but this is perfectly normal.
Once the initial index is in place, subsequent synchronizations will be much faster, even for very large folders.

# System Backup

Starting with release 1.4, a new share named `unicloud_backup` is automatically created.
A daily scheduled job creates a `.tar.gz` archive containing the files needed to migrate your installation to a new system.
The last seven backups are retained and rotated automatically.

**Connect at least one client to this share to keep a remote copy of your backups, or download them manually using the file manager.**

# SSH Security

As mentioned earlier, SSH public key exchange is handled automatically when you activate a client for the first time.
To improve security and prevent clients from opening an interactive SSH session on the server, SSH access is restricted to the Unison server command.
The `authorized_keys` file contains entries similar to the following:

```text
command="/usr/bin/unison -server" ssh-rsa AAAAB3NzaC1yc2EAAAADAQAB... CLIENT:testing-client1
```

A chroot jail could be added as an additional security layer in the future.

# Sync Events / Thresholds

## Events

One of the most useful features of UniCloud is the event log.
You can inspect individual synchronization events and view the corresponding Unison logs.
Events can be filtered by different criteria, making it easier to track synchronization activity and troubleshoot issues.

<img src="./docs/screenshots/events.jpg" />

To keep the SQLite database small, event logs are automatically purged by a daily scheduled task.
Event records are not deleted; only their associated logs are replaced with `None`.
You can configure the maximum number of events to retain using the `MAX_LOG_EVENTS` environment variable. The default is `5000`.

<img src="./docs/screenshots/event-detail.jpg" width="70%" />

## Home Assistant Integration

Why? Just because it's cool :-)
I use Home Assistant for many things, so I wanted to expose UniCloud entities in HA as well.
I haven't had time to develop a proper integration yet, but I may consider it in the future if there is enough interest.
For now, information about clients, the server, and shares is published to Home Assistant at a configurable interval (`HOME_ASSISTANT_PUSH_INTERVAL`).
Clients also expose binary sensors indicating their replica synchronization status (`InSync` / `OutOfSync`).
Configuration is simple: generate a Long-Lived Access Token in Home Assistant and configure all four `HOME_ASSISTANT_*` environment variables.
This is what it looks like in Home Assistant:

<img src="./docs/screenshots/ha_server.jpg" />

<img src="./docs/screenshots/ha_client.jpg" />

<img src="./docs/screenshots/ha_share.jpg" />

## Thresholds

To get a clear picture of whether a client is in sync, you can configure a synchronization threshold (in seconds) on the client configuration page.
Once configured, you can see whether a client is *Out of Sync* on the Clients page. The homepage will also display a warning whenever one or more clients are out of sync.

<img src="./docs/screenshots/client-info.jpg" />

## Simple File Manager

A simple file manager powered by [Flask Autoindex](https://flask-autoindex.readthedocs.io/en/latest/) is included in UniCloud.

<img src="./docs/screenshots/filemanager.jpg" />