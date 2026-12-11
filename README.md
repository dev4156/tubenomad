# <img src="assets/title-icon.png" width="22" height="33" alt="">&nbsp;TubeNomad

**Filter, local playlists and subscriptions for YouTube — no account needed.**

A browser extension for Chrome (Manifest V3) and Firefox 140+. Everything you hide, save or subscribe to is
stored locally in the extension and moves between browsers as a JSON file. No sign-in, no servers of its own,
no analytics: the extension talks only to YouTube.

![TubeNomad subscriptions feed: new videos from local subscriptions grouped by day, with Shorts and stream filters, playlists and channels in the sidebar](assets/feed.png)

## Features

### Hide what you don't want to see

Works on the home page, in search and in the recommendations next to a video. Channel pages are left alone.

- **Buttons on every video card** (on hover): **✕ Video**, **⊘ Words**, **⊘ Channel**, **◷ Later** and
  **＋ Subscribe**. Shorts get them too — the channel of a Short is found automatically. Every action can be undone.
- **Collaborations** (several channels on one video): **⊘ Channels** hides all of them at once.
- **⊘ Words** shows the words of the video title: pick the ones to block and they become keywords.
- **Keywords** filter video titles. The *Keywords* tab suggests words from the videos and channels you've
  hidden by hand, most frequent first.
- **Auto-hide overexposed recommendations**: a video that has already been shown N times (2 by default) is hidden
  for a week, and after M impressions (5 by default) — for good. Mixes and music sections are not touched.
- Switches in *Settings → Hiding videos*: suggested videos in the player when a video ends, **Sponsored** blocks,
  **YouTube Playables** and Shorts in the watch-page recommendations (all hidden by default); the strip of
  suggested videos at the bottom of the screen in fullscreen (shown by default).
- **Anti-adblock workaround** (on by default): removes ads and the "Ad blockers are not allowed" pop-ups
  from YouTube's responses before the player sees them. Works alongside uBlock or on its own.

### Local playlists

Buttons under the video:

- **♡ Liked**, **☆ Favorites**, **♫ Music**, **◷ Watch later** — built-in playlists; **＋ Playlist** — any
  playlist of yours or a new one;
- **⏱ Timecode** saves the current moment of the video — the link opens it right there;
- **History** fills itself after 5 seconds of watching (the last 5,000 videos are kept);
- **＋ Save playlist** copies any YouTube playlist, even thousands of videos, into a local one; press it again
  later to add the new videos;
- **▶ Play all** on a channel's *Videos* and *Shorts* tabs builds a playlist of the whole tab (up to 5,000
  videos) in the order picked on the page — Latest, Popular or Oldest — and starts playing at once.

Playlists are made for thousands of videos. Without an account YouTube plays at most 50 videos in a row,
so a long playlist plays in parts of 50, and the next part starts by itself. Shuffle, *Continue from #N*
and *Remove watched* are there too.

### Local subscriptions and the feed

- **＋ TubeNomad subscription** next to the channel under a video and in the channel header, **＋ Subscribe** on
  video cards;
- **Subscriptions feed** (the screenshot above): new videos from all your channels for the last 24 hours… month,
  newest first and grouped by day; *No Shorts / With Shorts / Shorts only* and *No streams / With streams /
  Streams only*, "Stream" and "LIVE" badges, search, **▶ Play all**, grid or list view. A channel can be hidden
  from the feed without unsubscribing. The feed opens instantly from the extension's storage;
- your playlists sit in the same sidebar and open just like the feed;
- **background checks**: channels are checked one at a time with a pause (30 s by default), each about once
  an hour, so YouTube never gets a burst of requests. The number of new videos shows on the extension icon;
- **check method**: the YouTube website (default), RSS or the official YouTube Data API with your own key.
  If one source doesn't answer, videos are taken from another;
- **import from Google Takeout**: the whole `.zip` (no need to unpack it) or separate CSV files — subscriptions
  and playlists, including Watch later and Liked;
- **video title language**: same as the interface, any of 33 languages, or the original titles.

### Video and display

- **PureBlack** — a pure black background for OLED screens, in the extension and on YouTube (with YouTube's
  dark theme);
- **White brightness in videos** — a 20–100 % slider: light tones get dimmer, black and dark tones stay as they are;
- **Light tones in videos** — as in the video, a dark theme for light frames (like Chrome's auto dark mode)
  or white → black;
- **Dim flashes in videos** (white and colored), made for OLED screens: a sudden jump to a bright frame is
  dimmed. Four strengths, up to *Black*, which removes the flash completely. Works in the player, in
  fullscreen, in Shorts and in previews;
- the **⚡ Flashes** and **☀** menus under the video change all this without leaving the page.

### Data and settings

- Export and import everything — hidden items, playlists, subscriptions, settings — as JSON, merging or replacing.
  Files from older versions are always accepted;
- clear watch history, auto-hide counters, the thumbnail and feed caches, YouTube cookies and site data;
- 33 interface languages and a switch for every button TubeNomad adds to YouTube.

## Installation

### Chrome, Edge and other Chromium browsers

Chrome 120 or newer. TubeNomad is installed as an unpacked extension:

1. Download `TubeNomad-<version>-full.zip` from **Releases** and unpack it.
2. Open `chrome://extensions` (`edge://extensions` in Edge) and turn on **Developer mode**.
3. Click **Load unpacked** and select the unpacked folder.
4. Reload open YouTube tabs.

**Updating:** load the new version's folder the same way. TubeNomad has a fixed extension ID, so the browser
replaces the old version and keeps your settings, playlists and subscriptions.
**Don't remove the old version first — removing an extension deletes its data.** You can also unpack the new
version over the old folder and press **Reload** on the extension's card.

### Firefox

Firefox 140 or newer; use `TubeNomad-<version>-firefox.zip` from **Releases**. Regular Firefox installs only
add-ons signed by addons.mozilla.org. An unsigned package can be loaded until the browser is closed:
`about:debugging#/runtime/this-firefox` → **Load Temporary Add-on…** → the `.zip` file. Firefox Developer Edition
and Nightly can install it permanently after setting `xpinstall.signatures.required` to `false` in `about:config`.

Firefox lets you revoke site access in `about:addons` → TubeNomad → *Permissions*; without access to
www.youtube.com the extension can't work on YouTube.

## YouTube Data API key (optional)

Each user gets a key of their own — free, in Google Cloud; *Settings* has step-by-step instructions. The key is
kept only in this browser's extension storage and is never exported. With a key the feed gets exact publish
times, durations, Shorts and streams (2 quota units per channel check).

The quota is 10,000 units a day and resets at midnight Pacific time; *Settings* shows how much the background
check uses. If the quota runs out or the key is rejected, the API is switched off for a while and videos come
from the other sources.

## Limitations

- The feed gets the **30 latest uploads** of each channel (Shorts and streams included) from the website and the
  API, 15 from RSS. Very active channels may miss some videos over a long period. Publish times from the website
  are approximate ("2 days ago").
- Since late 2025 YouTube's RSS often answers 404 — for some channels or for all of them at once. That's why
  TubeNomad checks the website by default.
- Without an API key RSS has no durations, so Shorts there are only what YouTube itself marks as Shorts, and
  streams are recognized via the channel's *Live* tab.
- The website API is internal and undocumented, so it may change.
- The buttons on YouTube depend on its page layout: after a YouTube redesign some of them may stop working until
  the next TubeNomad update.
- PureBlack on YouTube works only with YouTube's dark theme.

## Privacy

All data — hidden channels, videos and keywords, playlists, subscriptions, settings — stays in the extension's
local storage. TubeNomad needs no YouTube account and sends nothing to the developer or third parties. It only
makes requests to YouTube (`youtube.com`, and `i.ytimg.com` for thumbnails) and, if you add a key, to the
YouTube Data API at `googleapis.com`. Details are in the [Privacy Policy](PRIVACY.md).

## License

TubeNomad is proprietary software: you may install and use it and share unmodified official releases.
See [LICENSE.md](LICENSE.md).
