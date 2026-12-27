# APEX//RUSH — Midnight Circuit

A lightweight pseudo-3D arcade racing game designed for desktop and mobile browsers.

## Play
Open `index.html` on a web server or the published GitHub Pages URL. Desktop controls: Arrow keys or WASD to steer/accelerate/brake, Space for nitro. Mobile browsers get touch controls.

## Offline mode
The game has a service worker and a web app manifest. Open the published HTTPS URL once while online and wait until the top badge says **OFFLINE CACHE READY**. Then you can disconnect from the internet and reopen the same URL in the same browser, or install it as an app from the browser menu. The initial visit needs internet. Do not clear the browser's site data if you want the offline cache and best time to remain.

## Features
- Perspective pseudo-3D closed circuit with neon trackside scenery
- Rival cars, collision slowdown, nitro boost and lap timing
- Keyboard and touch controls
- Local best-time record
- Offline shell caching after the first online visit

All gameplay rendering is drawn locally using Canvas; there are no external libraries, fonts, APIs or remote assets.