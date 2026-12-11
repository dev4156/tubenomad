# TubeNomad Privacy Policy

Last updated December 11, 2026

This policy applies to the TubeNomad browser extension for Chrome and Firefox. TubeNomad hides unwanted videos on YouTube and keeps playlists and channel subscriptions locally in your browser. You can use it without signing in to YouTube.

## Information TubeNomad handles

- **Hidden items and filters.** TubeNomad stores the channels and videos you hide, including their titles and channel names, your keywords, and statistics of words from the titles of videos you hide by hand, which it uses to suggest keywords.
- **Recommendation impressions.** To auto-hide recommendations you have already seen several times, TubeNomad counts by video ID how often each video appears on the YouTube pages where counting is turned on. These counts are not included in exports.
- **Playlists and watch history.** TubeNomad stores the videos you save to its playlists, including timecodes, and a History playlist of the videos you watch for at least 5 seconds. It also remembers where you are in a long playlist so it can continue with the next part.
- **Subscriptions and the feed.** TubeNomad stores the channels you subscribe to in TubeNomad, the latest videos of those channels (titles, publish times, durations, view counts), cached channel and video details such as channel IDs, names and handles, and video thumbnails.
- **Settings and API key.** TubeNomad stores your preferences and, if you add one, your YouTube Data API key. The key is never included in exports.
- **YouTube pages and videos.** On YouTube, TubeNomad reads the video cards and pages you open — video IDs, titles, and channel names — to show its buttons and hide videos. If you turn on flash dimming or the dark theme for light frames, it analyzes video frames in your browser to measure their brightness; the frames are not stored or sent anywhere. A log of the brightness of recent frames is kept in memory and copied to your clipboard only when you choose to copy it.
- **Import and export.** TubeNomad reads a file when you choose to import it, including a Google Takeout archive or CSV files, and processes it in your browser. When you export your data, the browser saves a file containing your hidden items, playlists, subscriptions, and settings to your device.

TubeNomad keeps its data in the browser's local extension storage and Cache Storage, and a few technical values in YouTube's own site storage in your browser. The extension has no developer-operated backend, cloud sync, advertising, or analytics. The developer does not receive your hidden items, playlists, history, subscriptions, settings, API key, or usage data from the extension. TubeNomad does not sell user data or use it for advertising or credit decisions.

## Requests to YouTube and Google

TubeNomad sends HTTPS requests directly from your browser to `www.youtube.com` to retrieve channel pages and feeds, video and playlist details, and channel video lists. It uses them to build the subscriptions feed, identify channels, save YouTube playlists, and play a channel's videos, including during background checks of the channels you subscribe to. It loads video thumbnails from `i.ytimg.com`. If you add your own YouTube Data API key, TubeNomad also sends requests with that key and the IDs of channels, playlists, or videos to the YouTube Data API at `www.googleapis.com`.

YouTube and Google can receive the requested URLs and standard connection information such as your IP address. Some requests for public YouTube pages and feeds are made the way your browser normally makes them and can include your YouTube cookies if you are signed in to YouTube; requests to YouTube's website API and to the YouTube Data API are sent without cookies. TubeNomad does not read, store, or send your YouTube cookies or login credentials. [Google Privacy Policy](https://policies.google.com/privacy)

TubeNomad uses YouTube API Services when you add your own API key. By using this feature, you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms).

On YouTube pages, TubeNomad's anti-adblock workaround removes ads and anti-adblock messages from YouTube's responses before the page uses them. This happens in your browser and sends no data anywhere. You can turn it off in TubeNomad's settings.

When you open a link from TubeNomad, such as a video, Google Takeout, or Google Cloud, the destination can receive standard request information such as your IP address. The destination's privacy policy applies to those requests.

## Retention and your controls

- The History playlist keeps the last 5,000 videos. TubeNomad keeps up to 20,000 thumbnails, and cached channel and video details expire after 30 days.
- Videos hidden automatically return after the period you choose, unless they have reached the limit for being hidden permanently.
- When you unsubscribe from a channel, TubeNomad stops checking it, and its videos are removed from the feed cache at the next feed check.
- In TubeNomad's settings you can clear watch history, reset impression counters, restore automatically hidden videos, clear cached thumbnails and feeds, delete all TubeNomad data, and delete YouTube cookies and site data in this browser. You can also turn off background checks, auto-hide, flash dimming, and the anti-adblock workaround.
- Uninstalling TubeNomad removes its local extension data. To remove files you have exported, delete them using your operating system.

## Chrome Web Store Limited Use

TubeNomad's use of user data complies with the Chrome Web Store User Data Policy, including its Limited Use requirements. TubeNomad uses the data it handles only to provide and maintain its video hiding, playlist, and subscription features. [Chrome Web Store Limited Use policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use)

## Contact

For questions about this policy or how TubeNomad handles data, open an issue on TubeNomad's GitHub page or use the developer contact information on the page where you got the extension.
