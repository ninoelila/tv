# Nino e Lila TV

A full-screen player for the episodes of **Nino e Lila**, a preschool series about a family of four dragons, in Brazilian Portuguese.

**Watch:** https://ninoelila.github.io/tv/

It is one page, `index.html` (HTML, CSS and JavaScript together), and the episodes in `videos/`.
It is made to run in the TV's own browser.

## On the Samsung TV

1. Open the **Internet** app, go to `ninoelila.github.io/tv` and bookmark it.
2. Pick an episode: it plays full screen, and when it ends the next one starts by itself.
3. The page remembers the last episode watched.

| Remote | While watching | On the episode list |
|---|---|---|
| OK | Shows the list (pauses) | Plays the selected episode |
| Left / right | Back / forward 10 seconds | Moves between episodes |
| Up / down | Shows the list (pauses) | Moves between episodes |
| Back | Shows the list | Leaves the page |
| Play / pause | Pauses and shows the list | Plays the selected episode |

When the TV browser shows a pointer, point at an episode and press OK.

## Episodes

| Episode | Title |
|---|---|
| 1 | Um dia de Sol na Praia |
| 2 | Passeio na Fazendinha |
| 3 | A Mini-Cozinha |
| 4 | A Torre do Dragão |
| 5 | O Castelo de Areia |
| 6 | O Café do Vovô |
| 7 | Aula de Jiu-Jitsu |

## Add an episode

The episode studio does it by itself at the publish stage. By hand, from `project-family-animation/animation/`:

```
node scripts/tv-add.mjs --ep5redo --push
```

It copies the finished video into `videos/`, adds the episode to `EPISODES` in `index.html` in number order
(or updates it), commits and pushes; the site updates a minute or two later.

## Other pages

`sobre/`, `privacidade/` and `termos/` (style in `pagina.css`): the home page, privacy policy and terms that Google asks
for to let the episode studio publish on YouTube. The episode list does not link to them.

## Limits

- The videos are HEVC (H.265), 1080p, about 7 minutes and 55–90 MB each. Samsung TVs play HEVC.
  If a TV or browser can't, the page says so; converting the episodes to H.264 fixes that.
- GitHub Pages: each file under 100 MB, the whole site under 1 GB (about 13 episodes),
  about 100 GB of viewing a month (about 1,400 episode views).
- The repository is public: anyone with the link can watch and download the episodes.
  The page asks search engines not to list it.

## Other ways to watch

- **Phone or tablet:** open the same link; the episode list is one column.
- **iPhone, iPad or Mac to the TV:** play in Safari and tap AirPlay (Samsung TVs from about 2019 support it).
- **Android phone to the TV:** Smart View mirrors the phone's screen.
- **Offline:** copy the `.mp4` files to a USB stick and open them in the TV's media player.
