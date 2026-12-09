# GravaLite

A small, fast settings app for GravaStar Mercury keyboards on Windows. **Website: [tabitaustralia.github.io/gravalite](https://tabitaustralia.github.io/gravalite/)** It does what the GravaStar website does, and adds a few things it can't, like switching profiles automatically when you open a game.

> **Unofficial.** GravaLite is a fan-made app. It is not made, endorsed or supported by GravaStar. "GravaStar" and "Mercury" are trademarks of their owners and are used here only to say which keyboards the app works with.

## Download

1. Download **GravaLite-Windows.zip** from the [GravaLite website](https://tabitaustralia.github.io/gravalite/), or [download it directly](https://github.com/TabitAustralia/gravalite/releases/latest/download/GravaLite-Windows.zip).
2. Unzip it anywhere, for example your Documents folder.
3. Run **GravaLite.exe** with the keyboard plugged in by USB.

Windows may show **"Windows protected your PC"** the first time, because the app isn't code-signed. Click **More info**, then **Run anyway**.

GravaLite updates itself. When a new version is out, an Update button appears in the app.

## Keyboards

| Keyboard | Status |
|---|---|
| Mercury V75 HE | Tested daily |
| Mercury V60, V60 Pro, V60 Ultra | Supported, not yet tested on a real keyboard |
| Mercury V75 Pro, V75 Lite, V75 PC | Supported, not yet tested on a real keyboard |
| Mercury V98, V98 Pro | Supported, not yet tested on a real keyboard |

If your keyboard doesn't connect or something looks wrong, open **Device → Log** in the app, click **Copy log** and include it in an [issue](../../issues).

On the V60, V75 Pro/Lite/PC and V98, Mod-Tap, Snap Tap, macros and profile copying aren't available yet.

## What it does

- **Keys:** actuation point per key or for the whole board, Rapid Trigger with separate press and release sensitivity, top and bottom dead zones.
- **Lighting:** every effect, brightness, speed and direction, the side strip, per-key colours with a colour wheel and recent colours, and a Caps Lock colour.
- **Remap:** change what any key does, with or without Fn: other keys, media keys, mouse buttons, profile keys, and keys that open an app.
- **Mod-Tap, Snap Tap and macros** (Mercury V75 HE).
- **Profiles:** the keyboard's four onboard profiles, renamed and switched from the app, applied to several at once, or copied from one to another.
- **Games:** switches to a chosen profile when a game opens and back when it closes.
- **Looks:** over 20 themes, including one that matches your keyboard's lighting.
- **Hand-off to SignalRGB:** leaves the lighting alone while SignalRGB is in charge.
- Starts with Windows and sits in the tray, if you want.

## Privacy

No account, no tracking, no analytics. The only thing GravaLite fetches from the internet is the update check against this repository's releases on GitHub.

## Use at your own risk

GravaLite writes settings to your keyboard the same way GravaStar's own software does. It never sends firmware updates, factory resets or calibration commands. Still, it comes with no warranty: see the licence.

## Licence

[MIT](LICENSE)
