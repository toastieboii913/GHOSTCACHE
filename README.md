# ghostcache.exe

A tiny retro-inspired desktop simulator that runs entirely in your browser.

![Status](https://img.shields.io/badge/status-online-a5e6b5)
![Made with](https://img.shields.io/badge/made%20with-HTML%20%2F%20CSS%20%2F%20JS-8aa8ff)
![Dependencies](https://img.shields.io/badge/dependencies-none-a5e6b5)

## Features

- Desktop-style launcher with three mini apps
- Notepad with automatic local saving
- Clock that updates every second
- Tiny pretend terminal (`help`, `date`, `about`, `clear`, `hello`)
- Four accent themes
- Responsive layout
- No frameworks, build tools, or dependencies

## Run locally

1. Clone or download this repository.
2. Open `index.html` in a modern browser.
3. That's it. No npm install ceremony required.

## Project structure

```text
ghostcache/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Privacy

Notes and the selected accent color are stored in your browser's `localStorage`. Nothing is sent to a server. Clearing browser site data will clear the saved notes and theme.

The terminal is a visual simulation. It does not run operating-system commands.

## License

MIT. See [LICENSE](LICENSE).
