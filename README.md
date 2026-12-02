# Better Load

A Zen Browser mod that uses one clean, mobile-style progress line in the top bar while the selected tab loads.

The indicator appears only while the selected tab is loading. It uses Zen's built-in loading state, so no script or extra permissions are needed. Keep Zen's **Loading indicator** preference enabled for the mod to work.

## Preview

![Better Load preview](preview.gif)

## Install

The mod is intended for Zen's Mods catalog. Until it is listed there, use the CSS in `chrome.css` with Zen's local mod stylesheet editor.

## Motion

There are no percentages, labels, or controls. When the operating system requests reduced motion, the sweep is replaced with a static loading line.

## Colour

After installing from the Zen Mods Registry, open Better Load's settings and set **Loader color** to any valid CSS colour, such as `#8b5cf6`, `rgb(0 200 255)`, or `rebeccapurple`.

For a local stylesheet installation, change the `--better-load-color` value at the top of `chrome.css` (or your installed `userChrome.css`).

## Zen Mods submission

This repository includes the required mod metadata, GUI preference definition, and a 600×400 submission screenshot: [`screenshot.png`](screenshot.png). Zen's public Mods Registry submission workflow is currently unavailable while its theme-store repository is archived. Keep this repository public and submit through Zen's next official workflow when it reopens.

## Troubleshooting

If the indicator does not appear, is hard to see, or conflicts with another mod, see the [troubleshooting guide](TROUBLESHOOTING.md).
