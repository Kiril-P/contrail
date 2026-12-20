# Contrail

A macOS menu bar app that makes your cursor easy to follow in a recording or a live demo. Click and a ring appears. Drag and the trail changes color until you let go.

**[Download for Mac](https://github.com/Kiril-P/contrail/releases/latest)** · [Install with Homebrew](#install) · [Build from source](#build-from-source)

![A cyan trail follows a pointer in a figure eight. Clicks ripple out in cyan and pink, and a drag turns the trail amber.](docs/contrail.gif)

Press **⌃⌥T** to toggle the trail anywhere. Contrail works across displays and requires no permissions.

## Install

macOS 13 Ventura or later, on Apple silicon or Intel.

```sh
brew install --cask Kiril-P/tap/contrail
```

**Or download** the latest `Contrail-x.y.z.dmg` from [Releases](https://github.com/Kiril-P/contrail/releases) and drag **Contrail** into **Applications**.

Because the app isn't notarized yet, macOS blocks the first launch:

1. Open Contrail. When macOS says it can't verify it, click **Done**.
2. Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** next to the Contrail message. Confirm with your password or Touch ID, then click **Open**.

You only need to do this once. (On macOS 15 and later, Control-click → Open no longer skips this check.)

**Updates:** Contrail checks for updates once a day ([Sparkle](https://sparkle-project.org)) and installs them when you choose. Updates are verified with Contrail's EdDSA signing key, so they install without another Gatekeeper prompt. You can turn checks off or check now in **Settings → General**.

## Set up a demo

- **Recording a walkthrough?** Pick **Whisper** for a thin line and turn on **Clicks & drags** so viewers can tell exactly when you press and release.
- **Presenting on a projector?** Try **Neon** in size **L**. Turn on **High contrast** for slides with a white background.
- **Pointing out one detail?** Under **Settings → Activation**, pick a key for **Show trail only while holding**. The trail appears only while you hold your chosen modifier key.

![An outlined purple trail stays visible on a white background in High contrast mode.](docs/high-contrast.png)

<details>
<summary>Compare the six Looks, five trail styles and nine color presets</summary>

Click the Contrail icon in the menu bar and pick a **Look**: six hand-tuned trails, each shown live.

| Look | What it is |
| --- | --- |
| Neon | A classic cyan neon tube (the default) |
| Aurora | A teal-to-violet ribbon |
| Comet | An amber head shedding dust |
| Sparkler | A sunset tube throwing sparks |
| Dots | Violet breadcrumbs that linger |
| Whisper | A thin, quiet line for recordings |

Choose **S**, **M** or **L** in the menu bar to size any Look.

![Neon, Comet, Ribbon, Dotted and Sparks drawn along the same path.](docs/styles.png)

![Nine color presets shown against a dark background.](docs/presets.png)

**Settings…** (⌘,) has everything else: color, style (Neon, Comet, Ribbon, Dotted, Sparks), width, length, glow, taper, opacity, sparks, ripple size and colors, follow and hold. Changing any of them turns your trail into a **Custom** look, and **Reset** takes you back to the Look it started from.

</details>

## When the trail appears

- **Shortcut:** ⌃⌥T turns the trail on or off from anywhere. Change it in **Settings → Activation**.
- **Hold to show:** only draw while ⌥, ⌃, ⌘ or ⇧ is held, so the trail appears exactly when you want to point at something.
- **Per-app rules:** keep the trail always on in Keynote, or always off in a video player. A rule wins over the switch. Using the switch or shortcut in that app overrides the rule until you switch apps.
- **Games:** the trail and click rings turn off by themselves in games. Contrail recognizes games from their app info (a games category, Game Mode or game-controller support) and notices when an app takes over the mouse, as first-person games do. No setup needed. An "Always on" rule or the switch still wins.

None of this needs any permission. The shortcut uses the system hot-key API, and the hold key is read from mouse events Contrail already sees.

## Build from source

You need Xcode 26 or later.

```sh
git clone https://github.com/Kiril-P/contrail.git
cd contrail
open Contrail.xcodeproj   # then press Run
```

Or from the command line:

```sh
(cd Packages/ContrailCore && swift test)   # unit tests for the trail model
scripts/build-release.sh                   # universal, ad-hoc signed .zip and .dmg in ./dist
scripts/make-appcast.sh                    # signed Sparkle appcast for that zip (needs the signing key)
```

### How it works

| Piece | Where |
| --- | --- |
| Trail model: time-based length, linger, smoothing (1€ filter), teleport detection | `Packages/ContrailCore/Sources/ContrailCore/TrailEngine.swift` |
| Geometry: centripetal Catmull–Rom spline → tapered capsules | `Packages/ContrailCore/Sources/ContrailCore/TrailGeometry.swift` |
| Rendering: one instanced Metal draw per screen; the fragment shader computes the core, anti-aliasing and glow from the exact distance to each capsule | `Contrail/Rendering/` |
| Overlays: one click-through panel per screen, above full-screen apps, visible in screen recordings | `Contrail/Overlay/` |
| Menu-bar popover, Settings window, live preview | `Contrail/UI/` |

The trail samples `NSEvent.mouseLocation` once per display refresh. When the trail has faded, every display link pauses and only a mouse-moved monitor stays alive, so an idle cursor costs nothing. A few seconds later Contrail also gives back its screen-sized drawing buffers, so it idles at about 25 MB of memory (measured with `--benchmark` on a MacBook Pro).

The Metal shader is compiled at runtime from source, so you don't need Xcode's optional Metal toolchain download.

The app can also render the trail to a PNG without touching the cursor, which is handy for reviewing shader changes:

```sh
Contrail.app/Contents/MacOS/Contrail --snapshot out.png --preset sunset [--matte]
Contrail.app/Contents/MacOS/Contrail --snapshot-presets presets.png
```

<details>
<summary>Release history and roadmap</summary>

- [x] **0.1**: menu-bar app and glowing trail on every screen
- [x] **0.2**: customization (width, length, glow, taper, opacity, follow, hold), nine color presets, high-contrast mode for white backgrounds, live preview
- [ ] Letter gestures: draw a letter with the cursor to open apps, run Shortcuts, press keys, and more
- [x] **0.3**: click ripples, trail styles (Comet, Ribbon, Dotted, Sparks), toggle shortcut, hold-to-show, per-app rules
- [x] **0.4**: Looks, drag highlighting, auto-updates, Homebrew cask
- [x] **0.5**: clicks and drags as one gesture
- [x] **0.6**: automatic hiding in games and lower idle memory use

</details>

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Contrail is free software under the [GNU General Public License v3.0](LICENSE).

The name "Contrail" and the Contrail icon are not covered by the license. If you distribute a modified version, please give it a different name and icon.
