<div align="center">

# ♫ Sisme

### Your personal listening room.

A small, lovingly curated music player for the songs that stay with you.

[**Open Sisme ↗**](https://rahin4.github.io/music.html)

<br>

![HTML](https://img.shields.io/badge/HTML-semantic-ec8fbd?style=flat-square)
![CSS](https://img.shields.io/badge/CSS-responsive-9c8bff?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f2cf70?style=flat-square)
![No build step](https://img.shields.io/badge/build-none-78c9b0?style=flat-square)

</div>

---

## A calmer way to press play

Sisme is a browser-based music app with a handpicked collection of **27 tracks**. Find a song, save favorites, and settle into a responsive player with a soft gradient palette and custom SVG controls.

| ✦ Find your sound | ♡ Make it yours | ▶ Stay in rhythm |
| --- | --- | --- |
| Search songs by title or artist. Browse the full collection, favorites, or queue. | Save favorite tracks in your browser and come back to them later. | Play, pause, skip, seek, adjust volume, shuffle, and repeat. |

## Made for every screen

On desktop, Sisme pairs a focused sidebar with an album-art grid and a persistent player. On phones, navigation becomes compact, the collection scrolls in two columns, and playback controls stay within easy reach. The interface includes keyboard focus styles, accessible control labels, and reduced-motion support.

## Quick start

No installation, dependencies, or build step required.

```bash
git clone https://github.com/Rahin4/Rahin4.github.io.git
cd Rahin4.github.io
python3 -m http.server 8000
```

Then open [http://localhost:8000/music.html](http://localhost:8000/music.html). You can also open `music.html` directly in a browser; serving the files locally is recommended for consistent audio playback.

## Controls

| Action | Control |
| --- | --- |
| Play or pause | `Space` |
| Next track | `→` |
| Previous track | `←` |
| Seek or change volume | Use the player sliders |
| Save a favorite | Select the heart on a track or in the player |

Favorites are saved with `localStorage` in your current browser. They are not synced between devices.

## Project map

```text
├── music.html   # App structure and inline SVG icon set
├── audio.css    # Gradient theme, responsive layout, and player styling
├── audio.js     # Track catalog, search, favorites, and audio controls
├── musics/      # Local audio files
└── img/         # Track artwork
```

To add a song, place its audio and cover art in `musics/` and `img/`, then add its title, artist, audio path, and image path to the `tracks` list near the top of `audio.js`.

---

<div align="center">

Made with ♡ by [Ataharul Islam Rahin](https://github.com/Rahin4)

</div>
