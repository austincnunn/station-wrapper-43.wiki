# Emby and Jellyfin Servers

You can use shows and movies from **any Emby server on your Emby Connect account** on your channels, and from **any
Emby or Jellyfin server you have a login for**. That can be your own server, or a friend's server they shared with you.

You sign in, and that is the whole setup. The wrapper scans the server's libraries and makes a **list** for each one,
ready to put on a channel. You can also pick single shows on the Lists & files tab, the same way you do with your own media.

## How it works

The wrapper can only schedule files it can see. So for each Emby or Jellyfin library it uses, it makes a tiny **placeholder**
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

![Emby and Jellyfin servers, on the Sources tab of Settings: sign in with Emby Connect, or to a server by its address](images/emby.png)

Starting a new server whose videos all come from Emby or Jellyfin? The installer on the [Server Setup](Server-Setup) page asks about that and skips mounting a media share. Then carry on here.

1. Open **Settings**, then the **Sources** tab (`http://tv-server.local:5004/settings.html#sources`), and scroll to **Emby and Jellyfin servers**.
2. For Emby, under **Sign in with Emby Connect**, type your **Emby Connect** name (or email) and password and press **Sign in**. The password is only sent to Emby Connect. It is
   never saved. The wrapper keeps the tokens Emby gives it in `config/tuner/emby.json`, which only its owner can read.
   No Emby Connect, or a Jellyfin server? See [Adding a server by its address](#adding-a-server-by-its-address) below, then carry on from here.
3. If your account has more than one server, the page asks **Which servers do you want to use?** Untick the ones you
   don't want and press **Use these servers**. With only one server there is nothing to ask, so it is used.
4. That's it. The wrapper scans each server you picked, with a progress bar that counts the items. It chooses the libraries of **shows, movies and music videos**
   by itself, and makes a list for each one. A list is named after the server and the library, like
   `Basement - TV shows`. A library of a few hundred videos takes seconds. The first scan of a big server far away can
   take a quarter of an hour. The Sources tab says when the last scan finished and how many lists it made.
5. On the **Stations** page, put a list on a channel and build it. A show in a slot plays its episodes in order, with
   breaks, like any other show.

Want one show, not a whole library? Open **Settings → Lists & files**. Your libraries are
under `Emby/<server>/<library>`. Add a show, a season or a movie to a list of your own, or use a series directly on a
channel.

The wrapper scans the servers again every 6 hours (`EMBY_SYNC_HOURS`). New episodes get placeholders, and each
library's list picks them up by itself. Videos deleted from a server lose their placeholder. If a server can't be
reached, its placeholders stay until it's back.

## Leaving things out

Everything above happens without you choosing libraries. The ticks are there for when you want less, or more.

- **A server you don't want.** Untick it in the "Which servers" question, or press **None for now** to scan nothing.
  Later, tick the box beside a server's name on its card to use it. A server that was never scanned is scanned right away.
- **A library you don't want.** On the server's card, press **Choose libraries** and untick it. Press **Scan the
  servers now**. Its videos leave the Lists & files tab. Its list stays, so delete the list there if you don't
  want it.
- **A library that wasn't chosen for you.** Only shows, movies, music videos and mixed libraries are chosen. Tick
  another one (home videos, say) under **Choose libraries** and press **Scan the servers now**. It gets a list too.
- **A list you don't want.** Delete it on the Lists & files tab. A list is made once for each library, so it stays deleted.
- **A server you set up before this was automatic** keeps the libraries you ticked. Each of them gets a list at the
  next scan.

## Adding a server by its address

Jellyfin has nothing like Emby Connect, so you add each Jellyfin server by its address. You can add an Emby server the
same way: one that isn't on Emby Connect, or one on your own network you'd rather reach directly.

1. On **Settings → Sources**, in **Emby and Jellyfin servers**, find **Sign in to a server by its address**.
2. Pick **Emby** or **Jellyfin**.
3. Type the server's address, like `http://192.168.1.20:8096`. An IP with its port or a domain name both work: whatever you open the server with in a browser.
4. Type a user name on that server and its password. Press **Sign in**.
5. The server joins the list, already ticked, and is scanned at once. Its libraries become lists, as in step 4 above.
   There is no "Which servers" question here: you already named the one you want.

Things that differ from Emby Connect:

- **The password is sent to that server once**, to get a token. It is never saved. Make a user just for this if you
  like; it only needs to see the libraries you want.
- **It reads the original file** unless you say otherwise. For a server far away, type a number of kbps on its card and
  the server makes a smaller H.264 copy (that uses its CPU). `0` means the original file.
- **Remove** takes the server off the list. Its videos leave the Lists & files tab at the next scan.
- If the server stops accepting the token (someone signed the device out), the card says so. Add the server again.
- You don't need Emby Connect for this, and signing out of Emby Connect leaves servers added by address alone.
- An Emby server that is also on your Emby Connect account stays **one** server on the list. Its libraries and its
  folder are kept, and from then on it is reached on the address you typed.

## Client mode players

Players don't copy the placeholders. A player plays a channel that has Emby videos coming up by streaming it from the
server's tuner, like the guide channel. A channel that mixes your media and Emby videos is streamed whole.

## Good to know

- The `Emby` folder shows up on the Lists & files tab when the media pool is on (`SYNC_ENABLED=1`, as in [Server Setup](Server-Setup) step 3), or when the server has no videos of its own at all.
- A **Music Videos** library works too: its videos go in a folder per artist, `Emby/<server>/<library>/<Artist>/<Song>.mkv`, and the guide names each by artist and song. Music (songs without video) is not mirrored.
- Subtitles from Emby or Jellyfin aren't on these channels yet.
- **Sign out** forgets the tokens but keeps the placeholders, so your lists still work after you sign in again.
- A friend's server that only has an internet address must be reachable from your server. If it isn't, the Sources tab
  shows the error, and its programmes are black.
