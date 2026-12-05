# Monsoon Brawl

An original 2D fighting game set on a rainy Mumbai rooftop. You play Veda against Kaal, a computer opponent. First to win 2 rounds takes the match. It runs in any modern browser on phone or computer. There's nothing to install.

## Controls

| Action | Keyboard | Phone |
|---|---|---|
| Move | A / D or ← / → | ◀ ▶ |
| Jump | W or ↑ | ▲ |
| Punch | J | PUNCH |
| Kick | K | KICK |
| Block | L or ↓ | BLOCK (hold) |
| Monsoon Wave | I (when the wave bar is full) | WAVE |
| Pause | P | Pause button |

Tips: punch, punch, kick chains into a combo. Landing and taking hits fills your wave bar.

## Put it online with GitHub Pages

1. Create a new **public** repository on GitHub, for example `monsoon-brawl`.
2. Click **Add file → Upload files** and upload everything in this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` and this `README.md`. Then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, then choose branch **main** and folder **/ (root)**. Click **Save**.
4. Wait a minute or two. Your game will be live at `https://YOUR-USERNAME.github.io/monsoon-brawl/`.

## Install it like an app

Open the GitHub Pages link on your phone:

- **Android (Chrome):** tap **⋮ → Add to Home screen** (or **Install app**).
- **iPhone (Safari):** tap **Share → Add to Home Screen**.

It opens full screen from its own icon. Once you've opened it, it works offline too.

## Files

- `index.html` is the whole game: graphics, sound, the computer opponent and the controls.
- `manifest.webmanifest` sets the app name, icon and full-screen mode.
- `sw.js` caches the game so it works offline.
- `icon-192.png` and `icon-512.png` are the app icons.
