# Changelog

## 1.2.2

- Uses less power while apps are hidden. Each Dock check reads a tile's position, size, and badge in one request instead of three, the wallpaper is looked up only when screens, Spaces, or appearance change (and once a minute otherwise), idle checks let macOS group their wakeups, and veils are only redrawn when something about them changed.
- Stops checking the Dock while the displays are asleep or another user is active.

## 1.2.1

- Retries when the Dock's accessibility list is temporarily unavailable, so dimming recovers without another app event. Only logs a missing Dock list after more than three seconds of continuous failure.

## 1.2.0

- Adds a Dimming Strength submenu with Light, Medium, and Strong presets that apply immediately. Custom opacity values remain unchanged until a preset is selected.

## 1.1.1

- Fixes the look in Light Mode. Veils now take the color of the Dock's glass over your wallpaper instead of a fixed light gray, which showed as pale squares and gray circles on dark wallpapers.
- Fixes an undimmed sliver next to two-digit badges.

## 1.1.0

- Adds Report a Problem and Request a Feature to the menu, and shows the version.
- Logs errors to `~/Library/Logs/DimHidden/errors.log` so they can be reported.

## 1.0

- First release.
