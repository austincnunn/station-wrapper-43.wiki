# Server Setup

This page sets up Station Wrapper 43 on `tv-server`. When you're done, you'll have the dashboard running and Emby or Jellyfin showing your channels as live TV. You'll make the actual channels on the next page, [Making Channels](Making-Channels).

## What you need

- A Linux PC that is on all the time, with **Docker** and the **Docker Compose plugin**. These steps use Ubuntu, but any Linux with Docker works.
- A regular x86 PC (amd64) or an ARM one (arm64, like a Raspberry Pi 4 or 5). Docker picks the right image on its own. On ARM every stream is encoded by the CPU, so a Pi manages only one or two at once.
- Your videos, either on this PC or on a NAS share.
- A few GB of free space on the PC's **own disk**. Not on a network share. You'll see why below.
- Emby or Jellyfin, if you want to watch there. It can run on the same PC.

## How the videos are laid out

The wrapper doesn't care how your folders are named. These examples use a share with a folder per library:

```
//192.168.1.10/media
├── tv/          one folder per show, then seasons
├── movies/      one folder (or file) per movie
└── music_videos/
```

## The quick way: the installer

One line does steps 1, 2 and 5 below for you, and the first line of step 3:

```bash
curl -fsSL https://raw.githubusercontent.com/austincnunn/station-wrapper-43/main/install.sh | bash
```

Answer `server` to the first question. It then asks where your videos are, shows what it is about to do, and waits for a `y`. After that it:

- installs Docker, if the PC doesn't have it
- mounts your NAS share read-only, now and at every boot (it asks for the share's name, user and password)
- makes the folder `~/station-wrapper-43`, downloads the compose file into it, writes `.env` and starts the server
- asks whether your shows and movies come from an **Emby or Jellyfin server** you already have ([Emby and Jellyfin Servers](Emby-Servers)). If all of them do, it skips the questions about a videos folder and a NAS share: they are streamed from that server, so there is nothing to mount. When it's done, it tells you where on the dashboard to sign in to that server.
- on an ordinary PC (not a Raspberry Pi), asks whether you want the [Weather Channel](Weather-Channel) and for your ZIP code, and switches it on for you
- asks whether to **install new versions by itself**, daily or weekly

When it says `Done`, add the `SYNC_` lines from step 3 to `~/station-wrapper-43/.env` (and the key from step 4, if you want it), run `docker compose up -d` in that folder, and carry on from step 6. These guides call the folder `~/fieldstation42`: use `~/station-wrapper-43` instead, or give the installer your own name when it asks.

It is safe to run again. Run it again to change an answer, like switching the updates off. The repo's [reference](https://github.com/austincnunn/station-wrapper-43/blob/main/docs/REFERENCE.md#the-installer) lists everything it changes on the PC and how to run it without questions.

Would you rather do each step by hand? Start here.

## 1. Mount your videos (read-only)

Skip this step if the videos are already on this PC.

The server only ever reads your videos. Mounting the share read-only makes sure nothing can change them.

Install the tools for Windows-style (SMB) shares:

```bash
sudo apt-get install -y cifs-utils
```

Save the share's username and password in a file only root can read:

```bash
sudo install -m 600 /dev/stdin /root/.smbcredentials <<'EOF'
username=<share user>
password=<share password>
EOF
```

Make a folder to mount it on, and add a line to `/etc/fstab` so it mounts at every boot:

```bash
sudo mkdir -p /mnt/nas/media
echo '//192.168.1.10/media /mnt/nas/media cifs ro,credentials=/root/.smbcredentials,vers=3.0,uid=1000,gid=1000,iocharset=utf8,_netdev,nofail 0 0' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount /mnt/nas/media
ls /mnt/nas/media
```

You should see your library folders (`tv`, `movies` and so on).

## 2. Get the compose file

Everything lives in one folder: the compose file, a small settings file, and a `data` folder.

```bash
mkdir -p ~/fieldstation42
cd ~/fieldstation42
curl -LO https://raw.githubusercontent.com/austincnunn/station-wrapper-43/main/docker-compose.yml
```

You don't edit this file. It works as it is. Your own choices go in the settings file in the next step.

When it starts, Docker makes a `data` folder here. `data/` **must be on the PC's own disk.** It holds a SQLite database and thousands of symlinks. SQLite misbehaves on network shares, and most shares can't store symlinks at all. If it does land on a share, the container stops and its log says why.

## 3. Tell it where your videos are

Settings go in a file called `.env`, next to the compose file. Make it with the three lines most servers need. Change the parts marked `CHANGE`.

```bash
cd ~/fieldstation42
install -m 600 /dev/stdin .env <<'EOF'
# CHANGE: where your videos are on this PC
FS42_MEDIA_ROOT=/mnt/nas/media
# The "pool": one symlink for every video. Only these top-level folders are used.
SYNC_ENABLED=1
# CHANGE: your library folder names
SYNC_INCLUDE=tv,movies,music_videos
EOF
```

A few notes:

- **No `.env` at all also works.** Then the server looks for videos in a `media` folder next to the compose file. That's fine for trying it out.
- **Inside the container, your videos are always at `/mnt/media`.** Every link the wrapper makes points there. If you add a [remote player](Remote-Player) later, it mounts the share at that same path, so the links work there too.
- **`SYNC_INCLUDE`** lists the top-level folders to use. Folders not listed are ignored by the dashboard's Lists & files tab and by "follow" (more on that in [Making Channels](Making-Channels)). You can change it later on the dashboard too, under **Settings → General → Advanced**.
- **RAM.** The server reads the next videos into a 6 GB RAM disk, so playback never waits on the network. If the PC doesn't have 6 GB to spare, add `PREFETCH_CACHE_SIZE=2g` and `PREFETCH_MAX_MB=1800` to `.env`, or turn it off with `PREFETCH=0`.
- **Port 4242** is FieldStation42's own console. It has no login, so it only answers on the server itself. You don't need it for these guides. `FS42_CONSOLE_BIND=0.0.0.0` in `.env` opens it to your home network. Never open it to the internet.
- Every other setting is listed in the repo's [.env.example](https://github.com/austincnunn/station-wrapper-43/blob/main/.env.example). None of them is required.

## 4. Add the Emby or Jellyfin key (optional)

The key lets the guide show real show names, descriptions and posters.

1. In Emby: **Settings → Advanced → API Keys → New API Key**. Name it `fieldstation42`. (In Jellyfin: **Dashboard → API Keys**.)
2. Add three lines to `.env`. Change the parts marked `CHANGE`.

```bash
cd ~/fieldstation42
cat >> .env <<'EOF'
# CHANGE: your Emby or Jellyfin address
MEDIA_SERVER_URL=http://192.168.1.20:8096
MEDIA_SERVER_API_KEY=<paste the key>
# CHANGE: where Emby/Jellyfin sees the same videos
MEDIA_SERVER_MEDIA_ROOT=/media
EOF
```

**`MEDIA_SERVER_MEDIA_ROOT`** is where Emby or Jellyfin sees the share. If Emby's library points at `/media/tv/...`, put `/media`. The wrapper uses it to match a video to Emby's info about it.

Docker Compose reads `.env` by itself. Keep this file out of any git repo.

## 5. Start it

```bash
cd ~/fieldstation42
docker compose up -d
docker logs -f station-wrapper-43
```

The first start downloads the image, so it takes a minute. Press Ctrl+C to stop watching the log. The container keeps running.

After you change `.env`, run `docker compose up -d` again.

> **Set up before November 2026 with a compose file you wrote by hand from this page?** It keeps working. There is nothing you have to change.

## 6. Set the dashboard password

Open `http://192.168.1.20:5004` in a browser. The first visit asks you to choose a password. After that, the management pages need it.

![The dashboard on its first start: the Getting started card, the guide channel and the test pattern](images/dashboard-first-run.png)

## 7. Wait for the first pool scan

The first time it starts, the wrapper makes one symlink for every video in your `SYNC_INCLUDE` folders. This is called the **pool**. With a big library over a network share, it can take a while. The Lists & files tab and "follow" need it to finish first.

Watch for it in the log:

```bash
docker logs -f station-wrapper-43 2>&1 | grep -i pool
```

When it's done, the links are in `~/fieldstation42/data/catalog/media-links/`.

## 8. Connect Emby or Jellyfin

The wrapper pretends to be an HDHomeRun TV tuner. Emby and Jellyfin know how to use those.

In Emby, go to **Settings → Live TV**:

1. **Tuner Devices → Add → HDHomeRun.** Address: `http://192.168.1.20:5004`
2. **TV Guide Data Providers → Add → XMLTV.** Address: `http://192.168.1.20:5004/xmltv.xml`
3. If it asks you to map channels, the numbers already match. Just save.

Jellyfin is almost the same: **Dashboard → Live TV**, then add the tuner and the XMLTV guide with the same two addresses.

There are no channels yet. Make some on the next page: [Making Channels](Making-Channels).

## Changing settings from the dashboard

![Settings, the General tab: this machine, and the compose file's settings folded under Advanced](images/settings.png)

Most of the `environment:` settings in `docker-compose.yml` can also be changed on the dashboard's **Settings** page (in the top bar), on the **General** tab under **Advanced**: the pool sync (`SYNC_*`), the farm (`FARM_*`), followed folders (`FOLLOW_*`), the library scan, the schedule keeper's timing, prefetch (`PREFETCH_*`), and the media server address and path (`MEDIA_SERVER_URL`, `MEDIA_SERVER_MEDIA_ROOT`).

Values you save there are stored in `data/config/settings.json` and win over the compose file. Only the service that uses the changed setting is restarted. You can also configure [Client Mode Player](Client-Mode-Player) PCs and copy the server's sync token from the **Players** tab of the same page.

The container's role (`FS42_ROLE`), login switches (`DASHBOARD_LOGIN`, `DASHBOARD_EDIT`), folder paths and secrets (`MEDIA_SERVER_API_KEY`, `FS42_SYNC_TOKEN`) stay in `docker-compose.yml` and `.env`.

## Optional: encode on an Intel GPU

On an x86 PC with Intel graphics, live channel encoding can run on the GPU (`h264_vaapi`) instead of the CPU (`libx264`).

1. Pass the GPU render node into the `station-wrapper-43` service in `docker-compose.yml`:

```yaml
    devices:
      - /dev/dri/renderD128
```

2. In `~/fieldstation42/data/config/tuner/config.json`, set `"vcodec"` under `"video"` to `"h264_vaapi"` (and `"vaapi_device"` if your GPU is not `/dev/dri/renderD128`):

```json
  "video": {
    "vcodec": "h264_vaapi",
    "vaapi_device": "/dev/dri/renderD128"
  }
```

3. Run `docker compose up -d` to apply. Change `"vcodec"` back to `"libx264"` at any time to encode on the CPU again.

## What runs inside the container

You don't need to manage these. It helps to know they exist when you read the log.

| Part | What it does |
|---|---|
| FieldStation42 console | FieldStation42's own server. It builds channel lists (catalogs) and schedules. Port 4242. |
| Tuner and dashboard | The fake HDHomeRun, the live video for each channel, the XMLTV guide, and the web dashboard. Port 5004. |
| Sync | Keeps the pool of links matching the share, about once an hour. Refreshes the channels that changed once a day, around 4 am. |
| Follow | For every folder you "follow", links new episodes into its channel. Every 30 minutes. |
| Keeper | Adds schedule days so no channel ever runs out. It adds a day each morning. |
| Farm | Makes genre folders from `.nfo` files. Videos with no `.nfo` go into `Unclassified`. |
| Prefetch | Reads the next videos from the NAS into RAM ahead of time. |
| Emby mirror | Optional ([Emby Servers](Emby-Servers)): mirrors the libraries of your Emby and Jellyfin servers into `media-links/Emby/` every 6 hours, and makes a list for each. |

## Your files

```
~/fieldstation42/
├── docker-compose.yml
├── .env                    your settings and the Emby/Jellyfin key (keep it private)
└── data/
    ├── config/             mounted at /config
    │   ├── confs/*.json          one FieldStation42 config per channel
    │   ├── runtime/fs42_fluid.db the schedule and catalog database
    │   ├── tuner/config.json     tuner encoding and stream settings
    │   ├── tuner/sources.json    the Sources tab (live streams, 0600)
    │   ├── tuner/emby.json       Emby Connect tokens and chosen libraries (0600)
    │   ├── tuner/sync-token      the token client-mode players use (0600)
    │   ├── follows.json          followed folders
    │   ├── schedules.json        station designs saved by the Stations page
    │   ├── settings.json         keeper settings, Settings-page overrides and player settings
    │   └── auth.json             the dashboard password (hashed, 0600)
    └── catalog/            mounted at /app/catalog
        ├── media-links/          the pool: one link per video (plus Emby/ placeholders)
        └── by-genre/<list>/      the link folders your channels play
```

## Updating

```bash
cd ~/fieldstation42
docker compose pull
docker compose up -d
```

If you used the installer and answered `daily` or `weekly`, this happens by itself at 04:30. `sudo systemctl start fs42-update` does it now. To switch it on or off later, run the installer again.

Your channels and schedules are in `data/`, so they survive updates. To keep a safe copy, see [Backups](Backups).
