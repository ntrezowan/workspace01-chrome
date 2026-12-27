# Workspace01 for Chrome

Groups the tabs of one Chrome window into named workspaces. Switching moves live tabs in and out of the window, so they are not closed or reloaded.

Firefox version: [workspace01-firefox](https://github.com/ntrezowan/workspace01-firefox)

![Workspace01 popup in Chrome](store/screenshot01-dark-1280x800.png)

## Install

Needs Chrome 123 or later.

1. Clone or download this repo.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the folder.

## Use

- Click `+` to create a workspace. The first one takes the tabs already open. Later ones start with a blank tab.
- Click a workspace to switch, or use the arrow keys and `Enter`.
- Drag rows to reorder them.
- Hover over a row to hibernate, rename or delete it.
- The toolbar icon shows the first two letters of the current workspace.
- The tab count is outlined when a workspace is hibernated, and dashed when only its saved URLs are left.

| Action | What happens to the tabs |
| ------ | ------------------------ |
| Switch | Moved between windows, never closed |
| Hibernate | Unloaded from memory, and reloaded when opened again |
| Delete | Closed |
| Reset all workspaces | Open tabs move back to the main window; the workspace list and saved URLs are cleared |

## How it works

Chrome cannot hide tabs, so each inactive workspace is parked in its own minimized window. The first tab there is `park.html`, which identifies the workspace and keeps the window open.

The URLs of each workspace are also saved locally. If a parked window is gone, for example after Chrome restarts without restoring the session, switching opens the tabs again from those URLs.

## Notes

- Parked windows still show in Mission Control, Alt-Tab and the taskbar.
- On macOS, a parked window may appear for a moment when it is created.
- Pinned tabs stay in the main window and are never moved.
- Tabs in a tab group lose the group when they move.
- It does not run in Incognito.

## Permissions

| Permission | Why |
| ---------- | --- |
| `tabs` | Read tab URLs and titles, and move tabs between windows |
| `storage` | Save workspace names, order, tab URLs and titles |

It makes no network requests. See [PRIVACY.md](PRIVACY.md).

## Build

`./build.sh` creates `dist/workspace01-chrome-<version>.zip`.

## License

[MIT](LICENSE)
