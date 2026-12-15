# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A unit converter (length, weight, temperature) in one file, `index.html`, with its CSS and JavaScript inline. The single file is a requirement: don't split it up.

The owner is a beginner learning JavaScript from this code. Keep the plain-language comments that explain why, prefer simple constructs over clever ones, and explain how changes to the JavaScript work.

## Commands

There is no build step, linter, test suite or dependency to install. To run the app:

```
open index.html
```

To check behavior without a visible browser, print the page's DOM after its JavaScript has run:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --user-data-dir="$(mktemp -d)" --dump-dom "file://$PWD/index.html"
```

## Architecture

The script is organized as numbered `STEP 1` to `STEP 7` comment sections, and some comments refer to steps by number, so keep the numbering consistent.

- **Data drives the menus.** `units` maps category → unit name → size in base units (meters for length, grams for weight). The keys are also the labels shown to the user. Adding a length or weight unit takes one new line in `units`.
- **Adding a category** takes three matching changes: an `<option>` in the `#category` select, an entry in `units`, and a default pair in `startingUnits`.
- **Temperature is the exception.** Its `units` values are `null` because it needs offsets, not just multiplication. `updateResult()` sends it to `convertTemperature()`, which goes through Celsius. A new temperature unit needs a branch in both halves of that function; without one, it is silently treated as Celsius.
- **`updateResult()` is the only function that writes the result, the error message and the `invalid` class.** Every event listener ends by calling it. A category change must call `fillUnitMenus()` first.

## Behavior to preserve

- The number input is `type="text"` on purpose: `type="number"` hides invalid text from JavaScript, so "abc" would look the same as an empty box.
- An empty box shows a prompt in the result area, not an error. It is checked before `Number()` because `Number("")` is `0`.
- Numbers with commas (`1,000`) are rejected, and the error message says so.
- Rounding happens only for display, in `formatNumber()` (8 significant digits).
