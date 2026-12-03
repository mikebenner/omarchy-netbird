# Changelog

## 1.0.3 — 2026-12-03

Fixed: the PROFILES section never appeared, even with several profiles. The
profile table's id column was validated with the Unicode property escape
`\p{L}`, which Qt's V4 engine parses but never matches — so every printed id
failed the check, the whole table was judged malformed, and the list was
discarded. The charset is now ordinary ASCII: every id the printer emits is
either `default` or eight runes of a generated hex id.

Also fixed: the PROFILES and NETWORKS sections could stay missing for a whole
session on a count that had drifted. The service decides `panelOpen` from a
count of open panels, and the list reads hung off that count changing from
zero to one. A panel that opened before the shell had handed the shared
service over told the idle stand-in instead (which does nothing), and a widget
that was destroyed while open never paid its count back — either way the count
stayed high, `panelOpen` never changed again, and neither list was ever
requested. The panel now announces its open exactly once per instance and pays
it back exactly once, adopts a service that arrives after it is already open,
and the service starts the reads on every announcement rather than only on the
0-to-1 transition.

## 1.0.2 — 2026-10-16

The peer filter no longer uses a text input at all. Typing goes through a plain focus item that only ever sees the keys you press, and the query is shown as text, so nothing in the panel subscribes to the clipboard. Replaces the 1.0.1 change, which still created the input while the search was open.

Fixed: 1.0.0 and 1.0.1 declared `panelOpen` twice on the widget's idle stand-in, a QML error that kept the bar widget from loading. A smoke test (`test/smoke.sh`) now loads both files against the installed kit so this cannot slip through again.

## 1.0.1 — 2026-10-16

The peer search field is created only while the search is open. A Qt text input keeps the clipboard's paste state fresh even while hidden, and on Wayland that means the shell reads whatever another client offers on the clipboard, with no bound on size or time; raised by the marketplace's review of 1.0.0.

## 1.0.0 — 2026-10-15

The daemon state machine moved out of the bar widget into the plugin's own `service` entry point. The shell loads it once and every monitor's widget reads the same instance, so there is one `netbird status` poll per interval instead of one per monitor, one toggle gate, and bar icons that agree the instant you click.

Brought up to the conventions Omarchy's own panels follow since this plugin was written:

- The panel card is built on first open rather than at startup (`KeyboardPanel.content`).
- The palette singleton is qualified for Qt 6.12 (`Commons.Color`).
- Every `Text` that renders a value from the daemon or the management server declares `textFormat: Text.PlainText`, so a peer named `<img src=…>` can never make the shell fetch anything.
- IPC answers over the shell's own socket (`ShellIpc`), so `omarchy-shell mikebenner.netbird …` no longer pays the `qs ipc` startup on every call.
- The bar glyph is sized and centred the way the kit's own icons are.

Fixed: peer rows sat flush against the row edge (anchors margins on an unanchored layout). Renamed the icon's `state` to `status` so it is not read as Qt's state machine. New preview and screenshots; source-level tests guard every convention above.

## 0.1.1 — 2026-09-05

Networks, profiles, per-peer detail, SSH and ping, relay list, version notice.

## 0.1.0 — 2026-08-31

First release: bar glyph, keyboard-driven panel, peers with copy menus, SSO login.
