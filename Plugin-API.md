<!-- Built from docs/plugins/api.md by tools/wiki-sync. Edit that file, not this page. -->
# Plugin API reference

Everything a plugin page can call, hear and read. For building and testing a plugin, start with
the [plugin guide](Plugin-Guide); for what a plugin is allowed to do and who decides, see
[Permissions and trust](Plugin-Permissions).

The reference is split into pages:

| Page | What's in it |
| --- | --- |
| [The SDK](Plugin-API-SDK) | Loading the SDK, events, settings, your window, pop-ups, text fields, notices and helpers like `specIcon` and `buffIcon` |
| [Fight feeds](Plugin-API-Fight-Feeds) | The live feed, the combat feed, the players feed and saved logs |
| [Game feeds](Plugin-API-Game-Feeds) | The squad, position, game, wvw and build feeds |
| [Hotkeys, channels and the GW2 API](Plugin-API-Hotkeys-Channels-GW2-API) | Keys the player binds, messages between plugins, GW2 API tokens |
| [Game icons, the world and files](Plugin-API-World-and-Files) | `axidps.textures`, `axidps.world` and world layers, `axidps.files` |
| [Theming](Plugin-API-Theming) | CSS variables and body classes that follow the player's theme |
| [Wire protocol](Plugin-API-Wire-Protocol) | The `postMessage` messages under the SDK, for reference |

## At a glance

The whole API lives on `window.axidps`, set by the SDK the overlay serves at `/_sdk/axidps.js`.
Most of it needs no permission; the data feeds and the icon styling do.

| Area | Member | Kind | Needs |
| --- | --- | --- | --- |
| Lifecycle | [`ready(fn)`](Plugin-API-SDK#axidpsreadyfn) | call | |
| Events | [`on("fight")`](Plugin-API-Fight-Feeds#the-live-feed) | event | `fight` |
| | [`on("squad")`](Plugin-API-Game-Feeds#the-squad-feed) | event | `squad` |
| | [`on("players")`](Plugin-API-Fight-Feeds#the-players-feed) | event | `enemies` (verified) |
| | [`on("combat")`](Plugin-API-Fight-Feeds#the-combat-feed) | event | `combat` (verified) |
| | [`on("logs")`, `logs.fetch(name)`](Plugin-API-Fight-Feeds#saved-logs) | event, call | `logs` (verified) |
| | [`on("position")`](Plugin-API-Game-Feeds#the-position-feed) | event | `position` (verified); squad mates also need `squad` |
| | [`on("build")`](Plugin-API-Game-Feeds#the-build-feed) | event | `build` (verified) |
| | [`on("game")`](Plugin-API-Game-Feeds#the-game-feed) | event | `game` |
| | [`on("wvw")`](Plugin-API-Game-Feeds#the-wvw-feed) | event | `wvw` |
| | [`on("hotkey")`](Plugin-API-Hotkeys-Channels-GW2-API#hotkeys) | event | manifest `hotkeys` |
| | [`on("channel")`, `send(channel, data)`](Plugin-API-Hotkeys-Channels-GW2-API#channels) | event, call | manifest `channels` |
| | [`on("look")`](Plugin-API-Theming) | event | |
| | [`on("edit")`, `on("settings")`, `on("perf")`, `on("opened")`, `on("frame")`](Plugin-API-SDK#axidpsontype-fn) | event | |
| Storage | [`settings.get()`, `settings.set(obj)`](Plugin-API-SDK#axidpssettings) | call | |
| | [Manifest `settings`](Plugin-API-SDK#settings-in-the-hub) (options in the hub) | manifest | |
| Window | [`window.setTitle`, `setStatus`, `autoSize`, `resize`, `tip`, `toggle`, `close`, `show`, `hide`, `place`](Plugin-API-SDK#axidpswindow) | call | |
| GW2 API | [`gw2api.token()`](Plugin-API-Hotkeys-Channels-GW2-API#the-gw2-api) | call | `gw2api` |
| Notices | [`toast(text, kind)`, `sound(name)`, `copy(text)`](Plugin-API-SDK#notices-sounds-and-the-clipboard) | call | |
| Game icons | [`textures.targets`, `textures.set(rules)`, `textures.clear()`](Plugin-API-World-and-Files#axidpstextures) | call | `textures` (verified) |
| World | [`world.set(markers)`, `world.clear()`, `world.shapes`](Plugin-API-World-and-Files#axidpsworld) | call | `world` (verified); squad anchors also need `squad` |
| | [`world.layer(name)`: `set`, `hide`, `show`, `clear`](Plugin-API-World-and-Files#world-layers) | call | `world` (verified); textures and trail files also need `files` |
| Files | [`files.download`, `import`, `list`, `stat`, `usage`, `read`, `write`, `remove`](Plugin-API-World-and-Files#axidpsfiles) | call | `files` (verified); downloads also need `network` |
| Helpers | [`fmt`, `clock`, `esc`, `profColor`, `specIcon`, `buffIcon`, `BUFFS`, `fightStatus`, `emptyText`, `api`](Plugin-API-SDK#helpers) | value | |
| Network | `fetch` / `XMLHttpRequest` to your [`network`](Plugin-Permissions#network-hosts) hosts | browser | manifest `network` |
| Look | [CSS variables and body classes](Plugin-API-Theming) | CSS | |

"Verified" means the permission is a deeper one: it only loads once the registry has approved
the plugin (see [Trust](Plugin-Permissions#trust)). Underneath the SDK is a small
[`postMessage` protocol](Plugin-API-Wire-Protocol); you never need to use it directly.

## Versioning

`api` is the major version of everything in this guide. Within version 1, calls, events,
message types and fields are only ever added, never removed or changed. The overlay serves
`/_sdk/axidps.js` itself, so your plugin always runs with the SDK that matches the player's
axidps. A plugin for a later `api` is listed as "needs a newer axidps" instead of loading. A
breaking change would come as a new `api` that axidps loads beside the old one; see
[API versions](Plugin-Guide#api-versions) for how an old one is retired.

So a plugin can run on an axidps older than a feature it uses: check before relying on one.
Events are listed in `axidps.events`; calls are checked with `typeof`, like
`typeof axidps.window.close === "function"`. A permission whose API an older axidps lacks is
still granted there, it just gives nothing.
