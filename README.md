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

The line follows your Zen accent by default. To use a custom colour, change the `--better-load-color` value at the top of `chrome.css` (or your installed `userChrome.css`).
