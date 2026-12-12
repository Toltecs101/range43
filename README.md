# Range 43 · Breakwater

Range 43 is a first-person browser game. Play 6v6 matches with eleven computer players, take on the Last Light mission or practice in Free Range and the timed drill. Relay moves the scoring zone every 40 seconds. Hold it uncontested to score one point per second. First to 100 wins.

In either 6v6 mode, two eliminations within 3.6 seconds start Surge. It restores up to 20 health, resets slide cooldown and increases sprint speed for 3.6 seconds. Each additional elimination during this window renews the effect. The bar below the elimination notice shows the remaining time.

[Play Range 43](https://toltecs101.github.io/range43/) · [Watch the Surge trailer](https://toltecs101.github.io/range43/trailer.html)

The trailer shows choreographed in-engine action with an edited HUD.

## Run locally

Extract the complete project. In the folder with index.html, run the following command with Python 3 installed.

    python -m http.server 8000 --bind 127.0.0.1

Open http://127.0.0.1:8000/ in a WebGL browser with hardware acceleration. On macOS or Linux, use python3 if needed. The game loads models over HTTP, so opening index.html directly from a file manager may fail.

Everything needed to play is included. No package install, account, API key, build step or backend is required. Use Controls on the title screen for keyboard, controller and touch input. Landscape works best on a phone. The Performance setting reduces graphics load.

## Project layout

- index.html contains the lobby, HUD, menus and accessible labels.
- game.js contains the game loop, rendering, player movement, animations, bots, modes and Web Audio score. Search for relayStep, poseSoldier, startMode or boot to get started.
- ui.css defines the visual design and the responsive touch layout.
- The GLB files contain the game models, textures, and animation data.
- audio.zip contains the WAV effects. To edit them, extract the files and repack them at the root of a ZIP with compression set to Store. Other sound packs, the environment and font data ship alongside the game.
- three.min.js and GLTFLoader.js provide the WebGL engine and model loader.
- LICENSE.txt, CREDITS.txt and the MIT and OFL text files document permissions and attribution.

## Hosting

Serve these files as a static website. For GitHub Pages, select the main branch and publish from its root. Everything required for playback ships here. The game and trailer use relative asset URLs.

## Privacy and saved games

Progress and preferences use browser storage on the current origin. Clearing site data resets them. The game has no account service, analytics, external ad scripts or multiplayer backend. Hosting providers may log requests. Credit links open external websites only when followed.

## License scope

Original Range 43 game code and documentation are offered under MIT. Keep the license and attribution notices when sharing copies. Third-party code keeps its own license. Art, models, audio, fonts, and animation data are separate from the original code license, including media embedded inside JavaScript. See CREDITS.txt and the individual license notices. No general permission to extract or relicense third-party media is implied.

Bots in this edition use procedural animation. The trailer includes baked motion clips. All game modes and controls are included.
