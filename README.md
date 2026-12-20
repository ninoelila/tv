# Nino e Lila

A simple full-screen player for the episodes: `index.html` plus the videos in `videos/`.
The video fills the screen; the episode list shows over it when paused (OK or up/down on the remote opens it).

## Publish on GitHub Pages

1. Create a **public** repository on GitHub (free Pages needs a public repository) and push this folder.
2. In the repository: Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. After a minute the page is at `https://<user>.github.io/<repository>/`.

Anyone with the link can watch and download the videos. The page asks search engines not to list it (`noindex`).

Limits: each file under 100 MB, the whole site under 1 GB (about 13 episodes at ~70 MB),
about 100 GB of viewing a month (about 1,400 episode views).

## Add an episode

Copy the HEVC `.mp4` from `project-family-animation/episodes/<episode>/` into `videos/`,
add one line to `EPISODES` in `index.html`, commit and push.

## Watching on the TV

The videos are HEVC (H.265), 1080p. The TV or the device that receives the video must decode HEVC;
almost every TV and streaming stick made since about 2017 does.

| Way | How | Notes |
|---|---|---|
| **Chromecast / Google TV** (best) | Open the page in Chrome on the phone or computer, start a video, use the Cast button in the video's controls (on a computer, Chrome menu → Cast if it doesn't show). | The TV fetches the file itself, at full quality; the phone is the remote. Chromecast with Google TV, Google TV Streamer and Android TVs play HEVC; the old Chromecast (3rd gen) does not. |
| **AirPlay** | Open the page in Safari on iPhone, iPad or Mac, start a video, tap the AirPlay button in the controls. | Apple TV and AirPlay 2 TVs (Samsung, LG, Sony, from about 2019). |
| **The TV's own browser** | Open the address on the TV (Samsung Internet, LG browser, an Android TV browser). | Arrows move between episodes, OK plays; the next episode starts by itself. Some TV browsers are slow or don't play HEVC. |
| **HDMI cable** | Laptop to TV, open the page, full screen. | Always works if the laptop's browser plays HEVC (Chrome, Edge, Safari; not Firefox on Linux). |
| **USB stick (offline)** | Copy the `.mp4` files to a USB stick and open them in the TV's media player. | No internet needed; best for trips. |
