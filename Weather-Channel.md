# Weather Channel

This adds a channel that plays your local forecast in the style of the 1990s WeatherStar 4000, the one with the smooth jazz.

FieldStation42's own "web" channels render inside its Qt browser, which the server can't encode as a stream for Emby or Jellyfin. So the weather channel works a different way: a separate container opens the weather page in a hidden browser and turns it into a video stream, and the wrapper adds that stream as a channel.

```mermaid
graph TD
  ws4kp[WeatherStar 4000+ web page]
  ws4channels[ws4channels: captures the page as a stream]
  wrapper[Station Wrapper 43: Sources page]
  emby[Emby or Jellyfin]
  ws4kp --> ws4channels --> wrapper --> emby
```

You need two things:

- **WeatherStar 4000+** ([netbymatt/ws4kp](https://github.com/netbymatt/ws4kp)), the web page. Run it anywhere on your network. These steps assume it's at `http://192.168.1.10:8080`.
- **ws4channels** ([rice9797/ws4channels](https://github.com/rice9797/ws4channels)), the capture. It goes in the same compose file as the wrapper.

## 1. Set up the weather page

1. Open WeatherStar in a browser.
2. Type your town or ZIP code and turn on the screens you want (hourly, radar, extended forecast and so on).
3. Copy the **permalink**. It's the long link that saves all your choices.

Use the page's address on your own network, not one behind a login. The capture can't log in.

## 2. Add ws4channels to the compose file

Add this under `services:` in `~/fieldstation42/docker-compose.yml`, next to the wrapper:

```yaml
  ws4channels:
    image: ghcr.io/rice9797/ws4channels:latest
    container_name: ws4channels
    restart: unless-stopped
    mem_limit: 1096m
    cpus: 1.0
    ports:
      - "9798:9798"   # playlist.m3u and the stream
    environment:
      ZIP_CODE: "12345"              # CHANGE: your ZIP code
      WS4KP_HOST: "192.168.1.10"     # CHANGE: where WeatherStar runs
      WS4KP_PORT: "8080"             # CHANGE: its port
      VIEW_MODE: standard
      PERMALINK_URL: "<paste your permalink here>"
```

Start it:

```bash
cd ~/fieldstation42
docker compose up -d
```

Check that it works. This should print a short playlist:

```bash
curl -s http://192.168.1.20:9798/playlist.m3u
```

## 3. Add it as a channel

1. In the dashboard, open **Sources** and click **Add a source**.
2. Type: **a playlist** (m3u).
3. Address: `http://192.168.1.20:9798/playlist.m3u`
4. Mode: **Converted for browsers** (`convert`). Keep it on convert: `ws4channels` sends H.264 High 4:4:4 (`yuv444p`), which hardware decoders on TV boxes can't play without conversion.
5. First channel number: pick one, like `47`.
6. Save.

The weather channel joins your lineup. Emby and Jellyfin show it after their next guide refresh. If you use a [Client Mode Player](Client-Mode-Player) (or [Remote Player](Remote-Player)), it gets the channel too, with the same number.

## Changing what it shows

Set up the screens you want on the WeatherStar page, copy the new permalink, and paste it into `PERMALINK_URL`. Then run `docker compose up -d` again.
