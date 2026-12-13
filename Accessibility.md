## Make text easier to read

Open **Settings → Appearance → Style → Fonts and icons** to choose the interface font and size. See [Appearance](https://github.com/Vysp3r/Vela/wiki/Appearance) for how a change affects other apps.

Vela also reads these settings from `${XDG_CONFIG_HOME:-$HOME/.config}/vela/preferences.json`.

| Preference | Supported values |
| --- | --- |
| `textScale` | `1`, `1.15`, or `1.3` |
| `highContrast` | `true` for stronger borders and focus outlines |
| `largeTargets` | `true` for larger controls |
| `reducedMotion` | `true` for instant transitions and still particle wallpapers |

Keep a copy of your preferences before editing the file. Make manual edits between desktop sessions so Vela reads them at your next login.

## Use the keyboard

- **Tab** and **Shift+Tab** move between controls. **Enter** or **Space** activates a focused button.
- In Settings, **Ctrl+F** focuses search. **Down** enters the results and **Up** from the first result returns to search.
- **Escape** cancels the current edit or closes the current view. **F1** opens the shortcut reference.

Controls expose standard Qt accessibility labels and actions. See [Input and shortcuts](https://github.com/Vysp3r/Vela/wiki/Input-and-Shortcuts) for navigation keys.
