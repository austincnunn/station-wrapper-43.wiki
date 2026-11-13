# Client Mode Player

This is the easy way to put your channels on a TV. The player PC runs the **same Docker image** as the server, with one setting changed: `FS42_ROLE=client`. It then sets itself up:

- It copies the server's schedule, station list and catalog about once a minute. Only the parts that changed are sent.
- It plays the channels on the screen plugged into the PC. mpv draws straight to the screen, so there is no desktop to set up.
- It shows the channel number in the top left corner when you change channels.
- It tells the server how it's doing. The server's **Settings → Status** tab lists it under **Players**.

The older way, with a hand-built FieldStation42 install and an hourly copy over SSH, is still on the [Remote Player](Remote-Player) and [Syncing a Remote Player](Syncing-a-Remote-Player) pages. You don't need it if you use this page.

This only works on your own network (or a VPN like Tailscale). It is not made to run over the internet.

## What you need

- A server already set up from [Server Setup](Server-Setup), running a version with client mode.
- A PC for the TV (`tv-player`, 192.168.1.30 in these guides) with Ubuntu Server (or any Linux with Docker). An old laptop is fine. Intel graphics decode most video for free.
- An ARM PC (arm64, like a Raspberry Pi 4 or 5) works too: the image is built for both. This hasn't been tried on a Pi yet. A Pi 5 decodes H.264 on the CPU, which keeps up at 1080p.
- The TV hooked to the PC. Any output works: HDMI, VGA, or an adapter to a CRT.

## 1. On the server: copy the sync token

A player needs the server's **sync token**: a long password that lets it copy the schedule. The server makes one by itself
the first time it starts, so there's nothing to set up.

1. Open the server's dashboard and log in.
2. Go to **Settings** in the top bar.
3. Open the **Players** tab and click **Show and copy the token**.

![Settings, the Players tab: the sync token for a player PC](images/players.png)

You get a line like `FS42_SYNC_TOKEN=...`. Keep it for step 2. If your browser won't copy it, the line is selected:
press Ctrl+C (⌘C on a Mac).

The token only lets a player **read** the schedule. It can't change anything. Without it, the server answers `403`.

**Want your own token instead?** Put `FS42_SYNC_TOKEN=<long random text>` in the server's `.env`, and add
`FS42_SYNC_TOKEN: ${FS42_SYNC_TOKEN:-}` under `environment:` of the wrapper in `docker-compose.yml`. Yours wins over the one
the server made. To make the server forget its token and make a new one, delete `config/tuner/sync-token` and restart the
server. Then every player needs the new one.

## The quick way: the installer

With the token from step 1 to hand, one line on the player does the rest of this page (Docker, the media share, the two files and the start):

```bash
curl -fsSL https://raw.githubusercontent.com/austincnunn/station-wrapper-43/main/install.sh | bash
```

Answer `client` to the first question. It asks for the server's address, the token, the kind of screen and the media share, shows what it is about to do, and waits for a `y`. Then it:

- installs Docker, if the PC doesn't have it
- mounts the media share read-only at `/mnt/media`, now and at every boot
- makes `~/fs42-player`, downloads the compose file, writes `.env` and starts the player
- checks that the server takes the token, and tells you if a desktop is in the way of the screen
- asks whether to **install new versions by itself**, daily or weekly. Give the same answer on the server, so the two stay on the same version.

Two things it leaves to you: the **time zone** (the first command of step 2), and `FS42_DRM_CONNECTOR` in `~/fs42-player/.env` if the picture comes out of the wrong output (step 4).

It is safe to run again. The repo's [reference](https://github.com/austincnunn/station-wrapper-43/blob/main/docs/REFERENCE.md#the-installer) lists everything it changes on the PC.

Would you rather do each step by hand? Carry on here.

## 2. On the player: the basics

Set the **same time zone** as the server. If they differ, every show starts at the wrong time.

```bash
sudo timedatectl set-timezone America/New_York
```

Install Docker:

```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-v2 cifs-utils
```

## 3. On the player: mount the media share

The player reads the videos straight from the NAS. It must see them at **the same path as the server does**: `/mnt/media`. The schedule names every video by that path, so a different path means nothing plays.

Save the share's login in a file only root can read:

```bash
sudo install -m 600 /dev/stdin /root/.smb-media <<'EOF'
username=your-share-user
password=your-share-password
EOF
```

Add the share to `/etc/fstab` and mount it:

```bash
sudo mkdir -p /mnt/media
echo "//192.168.1.10/media /mnt/media cifs ro,credentials=/root/.smb-media,vers=3.0,iocharset=utf8,_netdev,nofail 0 0" | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount /mnt/media
ls /mnt/media
```

You should see the same folders the server has.

## 4. On the player: start it

Make a folder and get the two files:

```bash
mkdir -p ~/fs42-player && cd ~/fs42-player
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/austincnunn/station-wrapper-43/main/client/docker-compose.client.yml
curl -fsSL -o .env https://raw.githubusercontent.com/austincnunn/station-wrapper-43/main/client/.env.example
chmod 600 .env
```

Open `.env` and fill it in:

| Setting | What to put |
|---|---|
| `FS42_SERVER` | The server's address with port 5004, like `http://192.168.1.20:5004` |
| `FS42_SYNC_TOKEN` | The token from step 1 (paste the whole line) |
| `FS42_SCREEN` | `hd` for a modern TV, `crt` for an old 4:3 TV (see below) |
| `FS42_DRM_CONNECTOR` | Which output to use, like `HDMI-A-1` or `VGA-1`. Leave it out to use the first one that's plugged in. |
| `FS42_PLAYER_NAME` | The name the server's Status tab shows, like `living-room` |

To list the outputs your PC has, and which ones have a screen:

```bash
for c in /sys/class/drm/card*-*; do echo "$(basename $c): $(cat $c/status)"; done
```

Nothing else may be drawing on the screen. If the PC boots to a desktop, or logs in and starts X, turn that off first. mpv needs the screen to itself.

Start it:

```bash
sudo docker compose up -d
sudo docker logs -f fs42-player
```

The first copy takes a minute or two. Then you should see `client: ready: the player can start`, and the TV starts playing.

## Screen settings

`FS42_SCREEN` picks good settings for the kind of TV you have. Each one can be changed on its own in `.env`, or changed remotely on the server's **Settings → Players** tab (values set on the server win over `.env` and take effect on the player within a minute, without touching `.env` or restarting the container).

| | `crt` | `hd` | Change it with |
|---|---|---|---|
| Widescreen video | Cropped to fill the 4:3 screen | Shown whole | `FS42_PANSCAN` (0 to 1) |
| Screen mode | The screen's preferred mode | The screen's preferred mode | `FS42_DRM_MODE`, like `1024x768@60` |
| Picture scaling | `fast` (light on old PCs) | `high-quality` | `FS42_MPV_PROFILE` |
| Channels streamed from the server | 1500 kbps, 854x480 | 4000 kbps, 1280x720 | `FS42_STREAM_KBPS` (500 to 4000) |

Most channels play the video files straight from the NAS, at their own quality. Channels streamed from the server's tuner—the guide channel and any channel with [Emby Servers](Emby-Servers) videos coming up in the next 48 hours—use the `FS42_STREAM_KBPS` bitrate.

Other settings:

- `FS42_GAMMA` brightens the picture. Try `10` if a CRT looks too dark. It goes from -100 to 100.
- `FS42_BANNER_SECONDS` is how long the channel number stays up. The default is 8. `FS42_BANNER=off` turns it off.

After changing `.env` directly, run `sudo docker compose up -d` again.

## Changing channels

The player runs FieldStation42's remote control page at `http://192.168.1.30:4242`. Open it on your phone.

## Pay-per-view

If the server has a [pay-per-view channel](Making-Channels#add-a-pay-per-view-channel), the player sets itself up for it. There is nothing to change on the player.

- On that channel, the remote page's up and down buttons page through the movies, and **OK** (Enter) plays one.
- The menu is a web page drawn by FieldStation42's own browser, which needs X. So while the server has a pay-per-view channel, the player starts a bare X server of its own inside the container, and mpv draws in it too. Without one, mpv draws straight to the screen as before.
- X needs two more devices in `docker-compose.yml` (the file from step 4 has them):

```yaml
    devices:
      - /dev/dri
      - /dev/snd
      - /dev/tty0
      - /dev/tty7
```

`FS42_GAMMA` brightens the video, not the menu.

## Keeping it up to date

The player and the server must run **the same version**. Update the server first, then the player:

```bash
cd ~/fs42-player
sudo docker compose pull
sudo docker compose up -d
```

If they don't match, both the player's log and the server's Status tab say so.

If you used the installer and answered `daily` or `weekly` on both the server and the player, each updates by itself at 04:30 (a player that was switched off does it when it is next switched on). `sudo systemctl start fs42-update` does it now.

## When it doesn't work

| What you see | What to check |
|---|---|
| `the server refused the sync token` | The token in the player's `.env` must match the one the server's **Settings → Players** tab shows, exactly. |
| `the server has client sync switched off` | The server couldn't save its token (its `config` folder isn't writable), or it runs a version from before client mode. |
| `videos in the coming schedule are missing here` | The share isn't mounted at `/mnt/media`, or it's a different folder than the server's. Run `ls /mnt/media` on both. |
| `time zone ... is not the server's` | Set the same time zone on both (step 2), then restart the player. |
| Black screen, nothing in the log about mpv | Something else has the screen. Turn off the desktop or X login, then `sudo docker compose restart`. |
| Picture on the wrong output | Set `FS42_DRM_CONNECTOR`. |
| `X did not start, so the pay-per-view station can't be shown` | Add `/dev/tty0` and `/dev/tty7` to the devices (see [Pay-per-view](#pay-per-view)), then `sudo docker compose up -d`. |
| Choppy video on an old PC | Use `FS42_SCREEN=crt` or `FS42_MPV_PROFILE=fast`. Very new video formats (HEVC, AV1) may be too much for old graphics chips. |
