# Accessibility

Vela retains keyboard navigation, standard Qt control metadata and private visual
preferences for text scale (100%, 115%, 130%), higher contrast, larger targets and
reduced motion. These values load from Vela's private XDG preferences.
Color Scheme provides explicit
interface font and size choices. See [appearance](https://github.com/Vysp3r/Vela/wiki/appearance).

Shared typography and button/editor heights use Theme tokens, combining font size,
text scale and display scaling. Higher contrast strengthens secondary text, borders
and focus outlines while keeping unchecked switches distinguishable. Long labels
wrap, disabled controls leave keyboard traversal and focus stays visible in nested
scrolling areas.

Settings supports Ctrl+F for search, Down/Up through results, and Home/End in results
and section lists. Tab/Shift+Tab traverses enabled controls. Escape returns through
the current confirmation or navigation. F1 opens Shortcuts help.
See [Input and shortcuts](https://github.com/Vysp3r/Vela/wiki/input-and-shortcuts).

Magnifier, on-screen keyboard integration and dedicated screen-reader support are
outside the current scope. Vela does not bundle a reader service or native AT-SPI
adapter. Existing Qt accessibility labels, roles and actions remain in shared controls.

`tst_accessibility.qml` checks keyboard switches, scaling and contrast tokens.
Normal/scaled UI and navigation fixtures cover large text and higher contrast with
private preferences. Physical keyboard/IME behavior and long-label reachability on
actual monitors remain separate live checks in [acceptance](https://github.com/Vysp3r/Vela/blob/main/docs/acceptance.md).
