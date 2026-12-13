# Color Scheme, fonts and icons

**Settings → Appearance → Style** offers Automatic, Light, Dark and Pure Black. Light and
Dark follow the Adwaita 1.10 semantic colors in `Theme.qml`; Pure Black keeps Dark's
foreground/accent/status roles with black main surfaces. `SharedPalette.qml` supplies
the Adwaita Sans font default until an interface font is explicitly applied. Readability
and reduced-motion preferences remain.

## Fonts and icons

**Fonts and icons** lists installed font families, font sizes and icon themes.
Selecting a value applies it to Vela and desktop applications. The preview follows
the confirmed font. Opening Style refreshes the available choices. Errors appear
inline and failed changes leave the saved preferences intact.

`DesktopAppearanceService.qml` owns discovery and explicit application through
the Rust `appearance.style` operation. Qt supplies font families. The backend reads
icon themes from `~/.icons`, `$XDG_DATA_HOME/icons` and `$XDG_DATA_DIRS/icons`, omitting
cursor-only/hidden themes. Vela resolves application icons from the selected theme,
including inherited themes, split user/system roots and the hicolor fallback. Missing
icons retain the native/bundled fallback. Bundled symbolic control icons stay consistent
with Vela's light and dark modes. Installing applications refreshes the icon cache through
the native desktop-entry signal; no filesystem polling is added.

Apply changes only these desktop keys:

- GNOME interface `font-name` and `icon-theme` through native Gio settings.
- GTK 3/4 `gtk-font-name` and `gtk-icon-theme-name` in their private `settings.ini`.
- Qt 5/6 configuration-tool `Fonts/general` and `Appearance/icon_theme`, where the tool
  or its configuration is present.

Toolkit files are staged before publishing, with rollback on a reported write failure.
Existing comments and other keys are retained. Linked, malformed and unreadable files
produce an error instead of being replaced. Palette, widget style, cursor and fixed-width
font choices remain independent. Vela never changes the Qt platform integration or session
environment. Qt applications using another platform integration follow that integration's
defaults; application-specific fonts/themes and sandbox permissions can take precedence.
Some applications need reopening to pick up changed defaults.

Only a successful selection saves `fontFamily`, `fontPointSize` and `iconTheme`
in Vela's private preferences. Startup reads choices without reapplying toolkit settings.
The resolved icon cache stays in memory. Font size scales Vela's typography alongside
its existing readability and display-scale tokens.

## Color mode

Valid schedule edits save automatically through Preferences. Invalid, incomplete or equal
times remain drafts with inline validation. **Settings → Appearance → Wallpaper**
automatically saves its changes.

Vela reports the resolved light/dark preference through
`org.gnome.desktop.interface color-scheme`: Light reports `prefer-light`; Dark and
Pure Black report `prefer-dark`. Automatic mode reports each scheduled transition.
Reporting starts after preferences load and coalesces rapid changes through the Rust
backend's native Gio settings API. Failures appear in Color Scheme settings.
`gsettings-desktop-schemas` supplies the schema; GTK's Settings portal backend makes
this preference available to portal-aware applications. Vela does not replace the
portal's Settings interface or change existing portal selection.

Application widget themes, palettes and cursors remain independently configured. Vela does not
synchronize GTK/Qt palettes. Font and icon defaults follow successful selections in
**Fonts and icons**.
New desktop defaults do not force `QT_QPA_PLATFORMTHEME=qt6ct`.
The optional lock package contains a static black template; shell mode changes do not
rewrite it. The SDDM theme remains independent.

LibreWolf's default Resist Fingerprinting still reports light to websites. Following
the system preference in web content requires a browser-side choice; Vela never
changes browser privacy settings. Browser chrome can also use an independent theme.

Focused tests cover schedule validation, automatic saving, deferred startup,
in-flight changes, backend reconnection, write failures and both reported preferences.
Rust tests use a private memory settings backend and temporary toolkit files; the adapter
fixture applies fonts and icons through private keyfile settings and a test theme.
Private compositor fixtures cover shell rendering; installed applications
and the live session were not reconfigured during validation.
