# Listening hub

One widget for podcasts, Apple Music and BBC Sounds. It's a single HTML file with no build step, no account and no server code.

## What it does

- **Home** puts everything in one place: the episode you're part-way through (with Resume), new episodes from the shows you follow,
  your starred BBC live stations and your pinned Apple Music.
- **Podcasts**: search the Apple Podcasts directory, follow shows, and play episodes here. Your place in each episode is saved.
  You can also paste an Apple Podcasts link to open a show. The player has 15-second back and 30-second forward skips,
  speeds from 0.8× to 2×, a sleep timer, and lock-screen / media-key controls.
- **BBC Sounds**
  - *Live radio*: 16 stations (Radio 1 to 6 Music, World Service, nations and London). Each opens the official BBC Sounds
    player in a new tab. Star a station to keep it on Home.
  - *BBC podcasts*: a shelf of 14 BBC shows plus a BBC-only search. These play inside the widget from the BBC's public podcast feeds.
- **Apple Music**: search songs and albums, or paste any Apple Music link (playlists included). Music plays in Apple's
  official embedded player: full tracks if you're signed in to Apple Music in that browser, 30-second previews if not.
  Pin anything to keep it on Home.
- **One thing plays at a time**: starting a podcast closes the Apple Music player, and opening music pauses the podcast.
- **Backup**: Settings → Copy backup gives you a block of text you can paste into Restore on another device.
  Your library lives in that browser's local storage.

## Why some things open elsewhere

- **BBC live radio** has no public API. The BBC's stream service describes itself as part of BBC iPlayer's content
  protection and forbids unauthorised use. So the widget links to BBC Sounds for live radio and doesn't pull the streams.
- **Apple Music** only allows full playback inside its own player, through Apple's embed or MusicKit. Driving Apple Music
  from the widget's own controls, or reading your library and playlists, would need MusicKit JS and an Apple Developer
  token (paid Apple Developer Program). That's a possible next step.

## Run it

It needs to be served over the web (or opened from disk): it can't run inside a Claude artifact, because the artifact
sandbox blocks outside audio, embeds and API calls.

- **Live copy**: it's published as a Hugging Face Space at
  [huggingface.co/spaces/sidownes/listening-hub](https://huggingface.co/spaces/sidownes/listening-hub).
  To use it as an app, open the direct URL, <https://sidownes-listening-hub.static.hf.space>, in Safari and choose
  Share → **Add to Home Screen**. Use the direct URL rather than the Space page, which wraps the app in a frame.
- **Quickest**: download the `listen` folder and open `index.html` in a browser.
- **Your own hosting**: host the repo with GitHub Pages (repo Settings → Pages → Deploy from a branch → choose
  this branch and `/ (root)`). Open `https://<your-user>.github.io/fluffy-happiness/listen/` in Safari, then
  Share → **Add to Home Screen**. It opens full screen with its own icon, and audio keeps playing with the screen locked.

## Data sources

- Apple's public iTunes Search and Lookup APIs for podcast and music search, episode lists and artwork. These are rate-limited
  per device, so the widget caches results and spaces out requests. If you search very fast you may see "wait a minute".
- Episode audio comes straight from each podcast's own host (for BBC shows, the BBC's podcast feeds).
- Apple Music embeds come from `embed.music.apple.com`. BBC live links go to `bbc.co.uk/sounds`.
