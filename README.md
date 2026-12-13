# LeExtension Bundle

**One install for an 8-bit LeBron sprite buddy that reacts to your shortcuts, plus six VS Code color themes in Lakers, Cavaliers and Heat colors.**

![LeExtension sprite animation](https://raw.githubusercontent.com/bodlasahith/LeExtension/main/images/preview.gif)

## What's inside

| Extension | What it does |
| --- | --- |
| [LeExtension](https://github.com/bodlasahith/LeExtension) | Run **LeExtension: Show Sprite** and a pixel-art LeBron opens beside your editor. Copy, paste, cut, undo, redo, open file and the terminal toggle keep working as usual and also make him dribble, shoot and celebrate. |
| [LeExtensionTheme](https://github.com/bodlasahith/LeExtensionTheme) | Lakers, Cavaliers and Heat themes, each in a dark and a light variant. |

## Install

Search for **LeExtension Bundle** in the Extensions view, or install it from the [Visual Studio Code Marketplace](https://marketplace.visualstudio.com/items?itemName=SahithBodla.leextension-bundle). VS Code installs both extensions; you can uninstall either one on its own.

Then:
- **Sprite:** Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) → **LeExtension: Show Sprite**.
- **Theme:** `Ctrl+K Ctrl+T` (or **Preferences: Color Theme**) → pick a team.

## What's technically interesting

- The sprite is a webview canvas playing frames from sprite-sheet grids; frame size is derived from each sheet's real dimensions.
- Shortcuts are rebound to small commands that run the built-in VS Code action first, then message the webview. Clipboard and undo/redo bindings only apply in the text editor, so terminals and search boxes are untouched.
- This repo is an extension pack: its `package.json` lists the two extensions by Marketplace ID, and the `LeExtension/` and `LeExtensionTheme/` folders are git submodules for development only (excluded from the packaged `.vsix`).

## Develop

```bash
git clone --recurse-submodules https://github.com/bodlasahith/LeExtensionBundle.git
cd LeExtensionBundle
npx @vscode/vsce package   # builds leextension-bundle-<version>.vsix
```

Publish the two included extensions first; the pack only references them by ID (`SahithBodla.leextension`, `SahithBodla.leextensiontheme`).

## License

MIT
