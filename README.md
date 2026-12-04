# Phne

An interactive iPhone-style Home Screen that runs in the browser. It's a single file, `index.html`, with no build step and no dependencies.

![Home Screen](docs/home.png)

## Try it

Open `index.html` in a browser. On a computer it renders inside a phone frame. On a phone it fills the screen, and you can use Add to Home Screen to run it full-screen.

| Gesture | What it does |
| --- | --- |
| Swipe up on the lock screen (or press Enter) | Unlock |
| Tap an app or widget | Open it with the zoom animation; swipe up on the bar, or press Esc, to go home |
| Long-press an icon | Edit mode: icons jiggle, you can drag to reorder (hold at the screen edge to change page), and − removes an icon |
| Swipe sideways, or use ← → | Change Home Screen page |
| Pull down at the top right, or press C | Control Center: toggles, brightness (dims the screen), volume, now playing |
| Side button on the frame, or press L | Lock |

Also included: a live clock icon, calendar date and status bar time; your real battery level where the browser exposes it; a music widget that drives the Dynamic Island; light and dark mode; and Reduce Motion support.

## Styles

There are two Home Screen styles. Switch between them in the demo's own **Settings** app (page 2) → **Home Screen Style**, with the ✦ button in Control Center, or by pressing T. Your choice is remembered, and `index.html?theme=chrome` opens straight into Chrome.

- **Aurora** (default): warm gradient wallpaper and colorful icons.
- **Chrome**: liquid-metal icons with a light glint that sweeps across them, a deep-space wallpaper with a glowing energy streak and comic-style crackle, silver lock-screen clock and a cosmic-cyan accent.

![Chrome style](docs/chrome-home.png)

![Chrome icons](docs/chrome-icons.png)

### Use the Chrome look on your real iPhone

`icons/chrome/` has all 29 icons as 512×512 PNGs, and `icons/chrome-wallpaper.png` is a 1320×2868 wallpaper (iPhone 16 Pro Max resolution). Get them onto your phone first (download from GitHub, AirDrop or iCloud Drive) and save them to Photos.

For the wallpaper: Settings → Wallpaper → Add New Wallpaper → Photos.

For each app icon:
1. Open the **Shortcuts** app, tap **+**, then **Add Action** → **Open App**, and pick the app.
2. Open the shortcut's details and choose **Add to Home Screen**.
3. Tap the icon preview → **Choose Photo** → pick the matching chrome icon, name it, and tap **Add**.
4. Move the original app to the App Library so only the chrome version shows.

The icons are generic symbols (phone, messages, music and so on), not other companies' logos. The Calendar and Clock PNGs are snapshots, so they won't show the live date or time.

All app icons and artwork are original drawings, and the names, songs and people are made up.
