# Troubleshooting

Use this guide when Better Load is installed but is not visible or does not behave as expected.

## Quick checks

1. Confirm that the mod is enabled in Zen's Mods settings, then restart Zen.
2. In Zen's preferences, make sure the built-in **Loading indicator** is enabled. Better Load restyles Zen's own indicator; it does not create a separate one.
3. Load a page that takes a moment to respond. The indicator is shown only while the **selected** tab is loading, so it may be too brief to notice on cached or fast pages.
4. Temporarily disable other mods that change the tab bar, toolbar, or loading indicator, then reload Zen. A competing rule may hide or override the bar.

## The indicator never appears

First check the built-in Loading indicator setting. If it is off, Zen does not expose the element that this mod styles.

If it is on, test with a deliberately slow navigation and keep that tab selected. Background tabs and completed navigations do not show the effect.

If the mod is installed locally, re-copy the contents of [`chrome.css`](chrome.css) into Zen's local mod stylesheet editor, save, and restart Zen. If it is installed from a catalog, turn the mod off and on again, then restart.

## The indicator is in the wrong place or looks like the default bar

Better Load targets Zen's `#zen-loading-progress-bar` element. An incompatible Zen version or another mod can change that element or override this mod's rules.

* Update Zen and Better Load, then restart the browser.
* Disable other UI, toolbar, tab-bar, and loading-indicator mods to identify conflicts.
* If you maintain a local copy, make sure the complete current `chrome.css` is installed rather than only part of it.

If the problem persists after testing Better Load as the only enabled UI mod, include your Zen version, Better Load version, install method, and a screenshot in an issue.

## The line is hard to see or the colour is wrong

For a Mods Registry installation, open Better Load's settings and update **Loader color**. Enter a valid CSS colour with enough contrast against your toolbar, for example `#8b5cf6`.

For a local stylesheet installation, the colour is controlled by `--better-load-color` near the top of [`chrome.css`](chrome.css). Set it to a CSS colour with enough contrast against your toolbar, for example:

```css
:root {
  --better-load-color: #8b5cf6;
}
```

Save the change and restart Zen. If another mod defines the same variable or styles the loading bar with `!important`, disable that mod while testing.

## The line is not animated

Better Load intentionally uses a still line when the operating system requests reduced motion. Check your system accessibility setting for **Reduce motion** (or equivalent) if you expect the sweeping animation.

This is expected behaviour, not an installation failure.

## The line only flashes briefly

That is normal for quick navigations. Better Load follows Zen's loading state and disappears as soon as the selected tab finishes loading. Test with a slower page or an uncached reload to confirm it is working.

## Reporting a bug

Please include:

* Zen version and operating system
* Better Load version or commit
* Installation method (catalog or local stylesheet)
* Whether the built-in Loading indicator is enabled
* Other enabled UI-related mods
* A screenshot or short recording, plus steps to reproduce
