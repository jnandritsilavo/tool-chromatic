# Chromatic

A modern color palette generator for designers and developers. It runs entirely in the browser as a single HTML file, with no dependencies.

[Live demo](https://chromatic-8y9.pages.dev/)

## Features

- 12 ready-to-use trending palettes.
- 8 generation modes: Trending, Random, Pastel, Neon, Nature, Sunset, Ocean and Minimal.
- One-click copy: click any color to copy its hex code.
- Export to CSS, SCSS, Tailwind or JSON.
- History of the palettes you generated.
- Keyboard shortcut: press Space to generate a new palette.
- Responsive layout for all screen sizes.
- Dark interface.

## Getting started

```bash
git clone https://github.com/jnandritsilavo/tool-chromatic.git
cd tool-chromatic
```

Then open `index.html` in your browser. No build step or server is required.

## Usage

Generate a palette:

1. Choose one of the 8 modes.
2. Click Generate or press Space.
3. Click a color to copy its hex code.

Export a palette:

1. Click Export.
2. Choose a format: CSS, SCSS, Tailwind or JSON.
3. Click Copy.

Keyboard shortcuts:

| Key | Action |
|---|---|
| Space | Generate a new palette |
| Escape | Close the export dialog |

## Included palettes

| Name | Description |
|---|---|
| Aurora Borealis | Dark, mysterious tones |
| Sunset Gradient | Warm, vibrant colors |
| Minimal Mono | Professional shades of gray |
| Cyber Punk | Futuristic neons |
| Forest Dream | Soothing natural greens |
| Lavender Haze | Soft, elegant purples |
| Ocean Depth | Deep blues |
| Terracotta | Warm earth tones |
| Neon Tokyo | Nighttime urban palette |
| Cotton Candy | Playful pastels |
| Midnight Gold | Black and gold luxury |
| Nordic Frost | Clean Scandinavian style |

## Built with

- HTML5
- CSS3 (animations, Flexbox, Grid, CSS variables)
- Vanilla JavaScript (ES6+), no dependencies
- Google Fonts: Inter and JetBrains Mono

## Repository contents

```text
index.html    The whole application
LICENSE       MIT License
README.md     This file
```

## Contributing

Contributions are welcome.

1. Fork the project.
2. Create a branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add: my feature"`
4. Push the branch: `git push origin feature/my-feature`
5. Open a pull request.

Please follow the existing code style, test in several browsers and update the documentation when needed.

## Changelog

v1.0.0: initial release with 12 trending palettes, 8 generation modes, multi-format export and a responsive interface.

## License

Released under the MIT License. See [LICENSE](LICENSE).

## Acknowledgments

Google Fonts for Inter and JetBrains Mono.
