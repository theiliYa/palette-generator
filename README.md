# Palette Generator

A small color palette generator built with plain HTML, CSS and JavaScript.

![Preview of the Palette Generator app](./preview.png)

**Live demo:** [theiliya.github.io/palette-generator](https://theiliya.github.io/palette-generator/)

## Features

- Generates a palette of 5 related colors
- Click a color to copy its hex code (shows a short "copied" message)
- Lock colors you like, then generate again to keep them
- Picks dark or light text automatically based on the background brightness
- Undo the last generation and bring back the previous palette
- Copy the whole palette as CSS variables (`--color-1` … `--color-5`)
- Press `Space` to generate a new palette

## Run it

Open `index.html` in any modern browser. There is nothing to install.

## What I practiced

- Generating colors with HSL and converting them to hex
- Creating and updating elements from an array of data with DOM methods
- Event handling for clicks and keyboard shortcuts
- Using the Clipboard API with a fallback for older browsers

## License

MIT
