# Language Explorer

An interactive map of the world's languages that runs entirely in the browser. Explore about 85 languages as a force-directed family graph, or switch to a rotatable 3D globe coloured by the dominant language family of each country. Tap any language to see its speakers, where it is spoken, a fun fact, and three everyday phrases you can hear spoken aloud.

The whole app is one self-contained `index.html` file. There is no build step and no server to run.

![Language Explorer snapshot](docs/snapshot.png)

## Quick start

1. Clone or download the repository.
2. Open `index.html` in a modern browser.

An internet connection is needed, because the page loads D3, Datamaps and three.js from a CDN (see [Libraries](#libraries)). You can also serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

It also works on GitHub Pages without changes.

## Features

### Graph view

- Languages are grouped into **language families** (Indo-European, Sino-Tibetan, Afro-Asiatic, Niger-Congo, Austronesian, Dravidian, Turkic, Uralic and others), each with its own colour.
- Families expand into **branches** (for example Germanic, Romance, Slavic), then individual languages.
- Node size reflects the number of speakers (first and second language combined).
- Dashed lines link languages with known **contact** (shared vocabulary or influence, such as Arabic and Persian, or Spanish and Nahuatl).
- Drag nodes, pan, and zoom. Labels appear as you zoom in.
- Click a family chip in the legend to hide or show that family.

### Globe view

- A 3D globe with every country coloured by the language family of its most spoken language.
- Tap a country to see which languages are spoken there, ranked by speakers.
- From a language page, jump to the globe to highlight every country where it is spoken, and go back again.
- If WebGL or the map data fails to load, the app falls back to a plain country list.

### Language pages

Each language shows:

- Family and branch, speaker count, and rank among the languages on the map
- Countries where it is spoken
- A "Did you know" fact
- **Say it in ...**: Hello, How are you? and Thank you, with a button that reads them aloud using your browser's text-to-speech voices
- Linked languages you can click through to

### Other

- **Search** a language by name.
- **English / Turkish** interface toggle. Your choice is remembered in the browser.
- Light and dark themes that follow your system setting.
- Works on desktop and touch devices (tap, drag, pinch to zoom).

## Controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Select a language or country | Click | Tap |
| Move a node / rotate the globe | Drag | Drag |
| Zoom | Scroll wheel | Pinch |
| Close the detail panel | Close button or click empty space | Close button or tap empty space |

## Text-to-speech notes

Spoken phrases use the browser's built-in Web Speech API, so they depend on the voices installed on your device. If speech is unsupported, the app shows a message instead of playing audio. Chrome, Edge and Safari generally have the widest voice coverage.

## Libraries

Loaded from [cdnjs](https://cdnjs.com/):

- [D3](https://d3js.org/) 7.9.0 for the force-directed graph, zoom and drag
- [Datamaps](https://datamaps.github.io/) 0.5.9, used for its bundled world map geometry
- [three.js](https://threejs.org/) r128 for the globe

## Adding or editing languages

All data lives inside `index.html`. Each language is one line in the main data block:

```
code|Name|family|branch|speakers (millions)|countries|fun fact
```

For example:

```
fr|French|ie|Romance|310|France, Canada, ...|Official in 29 countries; ...
```

- `family` is a short key defined in the `FAM` table (for example `ie` for Indo-European).
- Phrases are in the `PH` block: `code|Hello|How are you?|Thank you|speech-language-tag`.
- Country lists for the globe are in the `ISO` block: `code:` followed by ISO country codes.
- Contact links are in the `CONTACT` string as `code-code` pairs.
- Turkish translations of facts are in the `TRD` block.

## Project structure

```
.
├── index.html        # the whole app: HTML, CSS, JavaScript and data
├── docs/
│   └── snapshot.png  # screenshot used in this README
└── README.md
```

## Data notes

Speaker numbers are approximate (first and second language speakers combined) and rounded for readability. They are meant for exploration, not as authoritative statistics.

## Browser support

Any recent browser with SVG, WebGL and Pointer Events support (Chrome, Edge, Firefox, Safari, and their mobile versions).

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

Copyright 2026 Nazım Dugan
