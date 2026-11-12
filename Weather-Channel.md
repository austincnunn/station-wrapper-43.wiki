# Weather Channel

This adds a channel that plays your local forecast in the style of the 1990s WeatherStar 4000, the one with the smooth jazz.

FieldStation42's own "web" channels need a full desktop to draw a web page, and the wrapper doesn't have one. So the weather channel works a different way. A separate container opens the weather page in a hidden browser and turns it into a video stream. The wrapper then adds that stream as a channel.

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
3. Open the **Share** tab below the weather display and click **Copy permalink**. The permalink is the long link that saves all your choices.
4. Turn on **kiosk mode** in the link. Paste it somewhere you can edit it, find `kiosk=false` and change it to `kiosk=true`:

   ```
   ...&radar=true&future-radar=true&kiosk=true&stickyKiosk=false&...
   ```

   If your link has no `kiosk=` in it, add `&kiosk=true` to the end instead.

Kiosk mode hides the location box, the tabs and the settings, so the forecast fills the whole picture. Without it the capture can end up showing the page's controls as well.

To check your link, open it in a browser. You should see only the weather display. Press `Ctrl-K` to get the controls back.

Use the page's address on your own network, not one behind a login. The capture can't log in.

## 2. Add ws4channels to the compose file

Don't edit `docker-compose.yml` itself. Save this as a second file beside it, `~/fieldstation42/docker-compose.override.yml`. Docker Compose reads both files together, and the wrapper's own file stays as you downloaded it.

```yaml
services:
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
      PERMALINK_URL: "<paste your permalink here, with kiosk=true>"
```

(Did you write the wrapper's compose file by hand from an older version of these guides? Then you can add the `ws4channels:` part under `services:` there instead.)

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
4. Mode: **Converted for browsers**.
5. First channel number: pick one, like `47`.
6. Save.

The weather channel joins your lineup. Emby and Jellyfin show it after their next guide refresh. If you use a [remote player](Remote-Player), it gets the channel too, with the same number.

## Changing what it shows

Set up the screens you want on the WeatherStar page, copy the new permalink, change `kiosk=false` to `kiosk=true` in it again, and paste it into `PERMALINK_URL`. Then run `docker compose up -d` again.
