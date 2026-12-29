# Photo Frame

A full-screen photo slideshow for iPad (landscape) that shows photos from Dropbox with live weather from a Tempest weather station in the corner.

- Open the page, add it to the Home Screen, then tap the screen and choose the gear to open Settings.
- The Tempest token and the Dropbox app key / sign-in are entered in Settings and stored only on that device. Nothing private is kept in this repository.
- Plays videos (MP4, M4V, MOV, WebM) from the same folder: muted by default, each plays to the end (or a set limit) before the next item.
- New, changed and deleted photos in the Dropbox folder are picked up within seconds (Dropbox change notifications), with a small once-a-minute change check as a backup.
- Settings → Show all photos opens a grid of every photo and video; tap one to show it now.
- Settings includes pass/fail connection tests and a demo preview.
- v3.7: Setup → Mac mini Station takes the Mac mini's home address (stored on the device only) with Get certificate / Check certificate links, and a green/red Mac mini test (secure port 8124: `/api/ping`, `/api/wind`, `/api/latest`, plus Tempest online as the backup). Test only; the weather still comes from Tempest online.
- v3.8: at home the live readings come from the Mac mini Station (secure port 8124): 3-second wind from `/api/wind` every 3 s, temperature, humidity and Station's corrected rain from `/api/latest` every 30 s; feels like is worked out from those. A my-yellow star in the top-left corner of the current-temp box means the readings are from the Mac mini. After 3 missed answers it falls back to Tempest online automatically and tries the Mac mini again every minute. The forecast always comes from Tempest online. The Mac mini test now accepts Tempest Eco-mode wind (sampled every 15 s when calm).
- v3.9: waits up to 12 s for the Mac mini's first answer (the Fire's first secure connection is slow), tries again every 30 s, switches straight after an all-green Mac mini test or a newly saved address, and Settings' bottom line shows the live source (and why the Mac mini isn't used, if it isn't).
- v5.7: swipe left for the next photo or video and swipe right for the previous one, anywhere on the screen (iPad and Fire); swiped items slide in, and fast repeated swipes are safe.
- v5.6: the wind box is now exactly the same width and height as the clock box.
- v5.5: the clock and wind boxes are back to their v5.3 size; the larger current-weather box stays.
- v5.4: the current rain wording drops the word "rain" (Light, Moderate, Heavy...), and the current-weather box (temp, icon, wording, rate, feels like, high) is larger; the forecast gaps are tighter to make room.
- v4.9: current-weather icon now follows your station's rain (heavier rain = more, longer drops under a darker cloud), and the rain behind the temp gets clearly thicker, longer, faster and more frequent as the rain gets heavier.
- v4.8: learned-forecast star now sits top left above each forecast icon, the same star as the current-temp box.
- v4.7: iPad: wind box and bottom weather boxes now use the clock's lighter see-through background.
- v4.6: forecast now starts 2 hours after the current hour (3:45 PM → 5 PM first); learned-forecast ★ can show on that first slot again; wind box matches the clock box height with a larger vane and numbers.
- v4.5: the wind dial and speed moved to their own box at the top right (top left if the clock is set to the top right); the forecast now runs 12 hours in 2-hour steps (6 readings).
- v4.4: blue removed from the wind dial: pointer in my yellow, white speed arc and flow lines, orange gust tick.
- v4.3: the wind dial is now the same as Whether (or not)'s iPad landscape dial: marker at the direction the wind comes from pointing in, moving flow lines downwind, blue speed arc and orange gust tick, all gliding smoothly between readings.
- v4.2: the forecast now uses the same sources as Whether (or not)'s Next 24 hours: sky icon, wording and next-hours icons from Environment Canada GEM via Open-Meteo (Tempest icons as backup); next-hours temperatures from the Amankenzie Learned forecast for the first 3 hours (yellow ★, optional Logs token in Setup), then Tempest's forecast. Two new green/red tests.
- v4.1: Tempest's "possibly thunderstorm" now shows "Chance of thunder" with a lighter icon (sun or moon peeking out, smaller faded bolt) instead of the full Thunderstorms icon.
- v4.0: the Amazon Fire goes back to Tempest online only (no Mac mini settings, test or star there); the iPad keeps the Mac mini Station live readings. The Fire re-enters full screen on every tap and shows "Tap anywhere for full screen" after opening or updating, to clear the white bar at the top.
