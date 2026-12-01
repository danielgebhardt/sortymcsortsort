> **Source of truth:** the home lab Forgejo server. This GitHub repository is a read-only copy, updated within minutes. Do not push or open pull requests here.

# Sorty McSort Sort

A block-sliding puzzle game for Android. Every block has an arrow, and tapping a block slides it that way. If the path is clear, the block slides off the board. If something is in the way, it bounces back and you lose a heart. Clear the board to win.

- 600 built-in levels in 20 chapters of 30, then endless generated levels after that
- A new kind of block every chapter for the first 180 levels, then remix chapters that combine them
- 3 hearts per level, saved progress, sound and vibration
- Stars reward planning: each bounce, using Undo, or using a hint costs a star (Undo and hints are unlimited)

### Chapters and block types

| Levels | Chapter | What's new |
| --- | --- | --- |
| 1–30 | Warm Up | Basics. **Walls** from level 12, **locks and keys** from level 20 |
| 31–60 | Sliders | **Sliders** (double arrows) slide as far as they can and *stay*. Slide too early and you can seal other blocks in |
| 61–90 | Twins | **Twins** (linked badge and dotted line) leave together. Both paths must be clear at once |
| 91–120 | Bombs | **Bombs** count down with every move. Dig them out before they reach zero |
| 121–150 | Spinners | **Spinners** turn a quarter clockwise every time another block leaves |
| 151–180 | Gates | **Gates** block a cell until the block with the matching key badge leaves |
| 181–600 | Remix | Two to five of the above per chapter, ending with *Everything* and *Grand Finale* |
| 601+ | Endless | The remix chapters repeat with freshly generated levels |

## Install it

Every push to `main` rebuilds all three with GitHub Actions.

### Web app: recommended, especially for iPhone and iPad

**https://danielgebhardt.github.io/sortymcsortsort/**

- **iPhone/iPad:** open the link in **Safari**, tap **Share**, then **Add to Home Screen**. Always start the game from that icon. A Safari tab keeps separate progress from the Home Screen app.
- **Android:** open the link in Chrome and tap **Install app** (or ⋮ → *Add to Home screen*).

It runs full screen, works offline after the first visit, saves progress on the device, and updates itself the next time you open it while online. There's no signing and nothing expires.

### Android APK

**https://github.com/danielgebhardt/sortymcsortsort/releases/download/latest/sorty-mcsort-sort.apk**

1. Download the file on your phone and open it.
2. If Android asks, allow your browser to *install unknown apps*.

New builds install over old ones and keep your progress.

### iPhone/iPad app (.ipa, sideloaded)

**https://github.com/danielgebhardt/sortymcsortsort/releases/download/latest/sorty-mcsort-sort.ipa**

This build is unsigned. Your own free Apple ID signs it when you install it, using one of these:

- **Xcode (on a Mac):**
  1. Run `pnpm ios`, then `pnpm ios:open`.
  2. In *Signing & Capabilities*, pick your **Personal Team** and change the bundle identifier if Xcode asks.
  3. Plug in the device and press Run.
  4. On the device, turn on *Settings → Privacy & Security → Developer Mode* and trust your developer certificate under *Settings → General → VPN & Device Management*.
- **AltStore (or SideStore):** install AltStore on the device, then open the `.ipa` with it and sign in with your Apple ID.

Limits of a free Apple ID: the app **expires after 7 days** and must be re-installed or refreshed (AltStore can refresh it automatically). You can have **at most 3** sideloaded apps at a time. This is why the web app is the easier way onto iPhone and iPad.

## Develop (it's a web app)

Node 24 (`.nvmrc`) and pnpm 12 from Corepack (`corepack enable` once; the version is `packageManager` in package.json).

```bash
pnpm install --frozen-lockfile   # the exact versions in pnpm-lock.yaml
pnpm dev       # open the printed URL; use your browser's phone emulation
pnpm test      # logic tests: rules, solver, generator, all shipped levels
pnpm build && node e2e/webapp.cjs   # web app: installable, service worker, offline (needs Playwright)
pnpm ios       # web build + iOS icons + cap sync ios (then `pnpm ios:open` on a Mac)
pnpm levels    # regenerate levels 31-600 after changing the difficulty curve (~10 min, 4 cores; 1-30 stay frozen)
pnpm exec tsx scripts/generate-levels.ts 91 100   # print difficulty stats for a range of levels
```

To try it on a phone during development, run `pnpm dev` and open the network URL on a phone connected to the same Wi-Fi.

## How it's built

| Piece | Tech |
| --- | --- |
| Game engine | [Phaser 4](https://phaser.io) (2D WebGL) |
| Language / bundler | TypeScript + Vite |
| Android and iOS wrappers | [Capacitor 8](https://capacitorjs.com) (the web build runs in a WebView; iOS uses Swift Package Manager) |
| Web app | `scripts/lib/webapp.ts` (Vite plugin): manifest, icons and an offline service worker; deployed to GitHub Pages |
| Saving | `@capacitor/preferences` (localStorage in the browser) |
| CI | `.github/workflows/android.yml`: tests, then the APK, the GitHub Pages web app, and an unsigned `.ipa` (macOS runner) |

```
src/
  core/        pure game logic, no Phaser (easy to test)
    board.ts       the rules: sliding, bouncing, locks, walls, sliders, twins, bombs, spinners, gates
    solver.ts      exact search (used for hints and difficulty ratings) and solution replay
    generator.ts   builds levels backwards so they are always solvable, and records the solution
    progression.ts chapters, tutorial levels and the difficulty curve
  scenes/      Menu, Levels (level select), Play
  ui/          buttons, icons, layout helpers
  audio/       synthesized sound effects, haptics
  levels/      levels.json (generated) + loader
android/       native Android project (generated by Capacitor)
ios/           native iOS project (generated by Capacitor; icons are generated by scripts/icon.ts, not committed)
assets/        icon and splash sources (Android: `pnpm dlx @capacitor/assets generate --android`;
               iOS and web icons are derived from the same files by scripts/lib/icons.ts)
e2e/webapp.cjs checks the built web app: installable, service worker, works offline
```

### Why every level is solvable

The generator builds each level backwards, as a list of steps the player will undo in reverse:

- **Place a block** whose path to the edge is clear right now. Blocks placed later leave earlier, so they're allowed to sit in its way.
- **Pull a slider back** along its line, but only if something sits right in front of it. In the real game, tapping it slides it forward to exactly that spot.
- **Turn spinners back** a quarter each time a block is placed, because in the real game they turn forward when that block leaves.
- **Gates, locks and bomb fuses** are added so that they still fit the recorded solution.

Every level ships with that solution, and the tests replay it through the real game rules for all 600 levels. Some boards have *traps*, moves that make the level unsolvable. When you hit one, you get Undo, and the hint button tells you when you're already stuck.

### How hard is a level?

Each candidate level is rated by **random play**: 120 simulated players who tap any block that can move, without thinking. From level 31 on, a level only ships if random play almost always fails (mostly 0–5% wins). Slider levels must also be impossible without sliding some slider partway. The generator builds that in deliberately: a loop of 2–4 blocks of varying sizes, woven through the board mid-level, often with a timing twist (a block plugs the slider's path, or sliding too early is a trap). Every slider must also *matter*: either the solution slides it partway, or sliding it at the wrong time is a trap. Any that don't are turned into plain blocks (`demoteUselessSliders`). The tests check all three rules across every shipped level.

### Never change finished levels

Levels 1–30 are frozen: `pnpm levels` copies them unchanged and the tests pin their hash. When more levels ship, raise `FROZEN` in `scripts/generate-parallel.sh` and update the pinned hash in `tests/generator.test.ts`. To rebuild a few specific levels, run `REPAIR="45 46" pnpm exec tsx scripts/generate-levels.ts`.

## Building the APK locally (optional)

You need Android Studio (or just the Android SDK) and Java 21:

```bash
pnpm cap:sync
cd android && ./gradlew assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

Or run `pnpm exec cap open android` to open the project in Android Studio and press Run.

## Publishing to Google Play (later)

- Play needs a signed **AAB** (`./gradlew bundleRelease`) made with your own release keystore. Keep the keystore secret: store it in GitHub Secrets, not in the repo. The committed `android/app/debug.keystore` is for sideloaded debug builds only.
- You need a Google Play developer account (one-time fee). New personal accounts must run a closed test with a group of testers before the app can go public.
- You also need a privacy policy. The game collects no data, so it can be short.
