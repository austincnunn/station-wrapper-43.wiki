# Emby and Jellyfin Servers

You can use shows and movies from **any Emby server on your Emby Connect account** on your channels, and from **any
Emby or Jellyfin server you have a login for**. That can be your own server, or a friend's server they shared with you. You pick shows on the Files page and put them on channels, the same
way you do with your own media.

## How it works

The wrapper can only schedule files it can see. So for each Emby or Jellyfin library you choose, it makes a tiny **placeholder**
for every show episode and movie. A placeholder is a black video, about 1.5 KB, exactly as long as the real one. It also
gets a `.nfo` file (for the guide) and the poster.

The placeholders go in your media pool, in a folder called `Emby` (Jellyfin servers go there too):

```
Emby/<server>/<library>/<Show>/Season 01/<Show> - S01E01 - <Title>.mkv
Emby/<server>/<library>/<Movie (Year)>/<Movie (Year)>.mkv
```

When a channel airs a placeholder, the tuner gets the **real** video from that Emby server, starting at the right
second. Nothing is read from Emby while nobody is watching.

- **A server on your network:** the tuner reads the original file. Emby does no work.
- **A server over the internet:** the tuner asks that server to make a smaller H.264 copy (6000 kbps unless you change
  it). That uses the other server's CPU, and it shows as someone watching on their dashboard.

## Setting it up

Starting a new server whose videos all come from Emby or Jellyfin? The installer on the [Server Setup](Server-Setup) page asks about that and skips mounting a media share. Then carry on here.

1. Open the **Sources** page (`http://tv-server.local:5004/iptv.html`) and scroll to **Emby and Jellyfin servers**.
2. For Emby, sign in with your **Emby Connect** name (or email) and password. The password is only sent to Emby Connect. It is
   never saved. The wrapper keeps the tokens Emby gives it in `config/tuner/emby.json`, which only its owner can read.
   No Emby Connect, or a Jellyfin server? See [Adding a server by its address](#adding-a-server-by-its-address) below, then carry on from here.
3. Tick a server. Press **Choose libraries** and tick the ones you want.
4. Press **Read the servers now**. A library of a few hundred videos takes seconds.
5. Open the **Files** page. Your libraries are under `Emby/<server>/<library>`. Add a show, a season or a movie to a list,
   or follow it so new episodes are added on their own.
6. On the **Stations** page, put the list on a channel and build it. A show in a slot plays its episodes in order, with
   breaks, like any other show.

The wrapper reads the servers again every 6 hours (`EMBY_SYNC_HOURS`). New episodes get placeholders. Videos deleted
from a server lose theirs. If a server can't be reached, its placeholders stay until it's back.

## Adding a server by its address

Jellyfin has nothing like Emby Connect, so you add each Jellyfin server by its address. You can add an Emby server the
same way: one that isn't on Emby Connect, or one on your own network you'd rather reach directly.

1. On the **Sources** page, in **Emby and Jellyfin servers**, find the row that starts with an **Emby / Jellyfin** choice.
2. Pick **Emby** or **Jellyfin**.
3. Type the server's address, like `http://192.168.1.20:8096`.
4. Type a user name on that server and its password. Press **Add a server by its address**.
5. The server joins the list, already ticked. Carry on from step 3 above.

Things that differ from Emby Connect:

- **The password is sent to that server once**, to get a token. It is never saved. Make a user just for this if you
  like; it only needs to see the libraries you want.
- **It reads the original file** unless you say otherwise. For a server far away, type a number of kbps on its card and
  the server makes a smaller H.264 copy (that uses its CPU). `0` means the original file.
- **Remove** takes the server off the list. Its videos leave the Files page at the next read.
- If the server stops accepting the token (someone signed the device out), the card says so. Add the server again.
- You don't need Emby Connect for this, and signing out of Emby Connect leaves servers added by address alone.
- An Emby server that is also on your Emby Connect account stays **one** server on the list. Its libraries and its
  folder are kept, and from then on it is reached on the address you typed.

## Client mode players

Players don't copy the placeholders. A player plays a channel that has Emby videos coming up by streaming it from the
server's tuner, like the guide channel. A channel that mixes your media and Emby videos is streamed whole.

## Good to know

- The `Emby` folder shows up on the Files page when the media pool is on (`SYNC_ENABLED=1`, as in [Server Setup](Server-Setup) step 3), or when the server has no videos of its own at all.
- A **Music Videos** library works too: its videos go in a folder per artist, `Emby/<server>/<library>/<Artist>/<Song>.mkv`, and the guide names each by artist and song. Music (songs without video) is not mirrored.
- Subtitles from Emby or Jellyfin aren't on these channels yet.
- **Sign out** forgets the tokens but keeps the placeholders, so your lists still work after you sign in again.
- A friend's server that only has an internet address must be reachable from your server. If it isn't, the Sources page
  shows the error, and its programmes are black.
