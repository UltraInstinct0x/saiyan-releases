# Saiyan Browser for macOS

Saiyan is a web browser for the Mac. Pages are rendered by Chromium, and everything around the page (the sidebar, Spaces, the command bar, the Library and Settings) is a native macOS interface written in SwiftUI.

This repository is the public home for Saiyan's downloads and release information. It contains no source code.

**[Download Saiyan for macOS (Apple silicon)](https://github.com/UltraInstinct0x/saiyan-releases/releases/latest/download/Saiyan-macOS-arm64.zip)**

Every release, with its notes and checksum, is listed on the [Releases page](https://github.com/UltraInstinct0x/saiyan-releases/releases).

## At a glance

| | |
|---|---|
| Current version | 0.1 (build 1), development preview |
| Platform | macOS 14 Sonoma or later, Apple silicon (M1 or newer) |
| Engine | Chromium 156 through the Chromium Embedded Framework (CEF 156) |
| Distribution | Direct download, signed with Developer ID and notarized by Apple |
| Bundle identifier | `dev.supersaiyan.saiyan` |
| Developer | Gokhan Guney (Apple team ID `GM3SRSD642`) |
| Price and accounts | Free. No account is needed to download, install or browse |

## Install

1. Download **`Saiyan-macOS-arm64.zip`** from the link above, or from the **Assets** list of the newest release. The "Source code" archives that GitHub adds to every release only contain this README.
2. Open the zip. macOS extracts **Saiyan.app** next to it.
3. Drag **Saiyan.app** into your **Applications** folder.
4. Open Saiyan. Because it was downloaded from the internet, macOS asks once whether you want to open it. The app is notarized, so Gatekeeper accepts it without any extra steps.

To update, download the newer release and replace the app in Applications. Your tabs, Spaces and settings are kept, because they are stored outside the app.

## First launch

A short guide introduces Saiyan the first time it opens. Every step can be skipped.

- **Your account.** Saiyan accounts do not exist yet. You browse without one, and nothing is created or sent.
- **Bring your tabs.** If Safari, Google Chrome or Arc is on the Mac, Saiyan can bring over their tabs, Favorites and Spaces. It only reads that browser's files. Passwords and cookies stay where they are. macOS may ask for Full Disk Access before Saiyan can read Safari's data.
- **Private by default.** Ads and trackers are blocked from the start, and nothing syncs.
- **Open links in Saiyan.** You can make Saiyan your default browser. macOS always asks you to confirm.

When the guide ends, your first Space is ready. Press ⌘T to open anything.

## A five minute tour

1. Press **⌘T**, type a web address or a search, and press Return.
2. Follow a link, then press **⌘[** to go back and **⌘]** to go forward.
3. Drag the tab onto **Favorites** at the top of the sidebar, or choose **Add to Favorites** from the tab's menu.
4. Click **+** at the bottom right of the sidebar to create a second Space. Give it a name, a color and an icon or emoji, then open a few sites in it.
5. Press **⌃1** and **⌃2** to switch between the two Spaces. Each one keeps its own tabs.
6. Click **Library** at the bottom left (or press **⇧⌘L**) to see Downloads, Notes, Easels and Archived Tabs.
7. Press **⌘F** to find text on a page and **⌘=** to zoom in.

## Features in this preview

**Sidebar and tabs**
- Favorites: up to 12 sites, always one click away in every Space.
- Pinned tabs and folders for the sites you keep, and Today tabs for everything else.
- Drag a tab between Pinned and Today to pin or unpin it, or into a folder. Every move can be undone.
- Today tabs you have not looked at for a while move to Library ▸ Archived Tabs, so the sidebar stays short. You choose the delay in Settings.
- Resize the sidebar by dragging its edge, or hide it with ⌘S. When hidden, it slides back in when the pointer reaches the left edge of the window.

**Spaces**
- Separate groups of tabs for work, projects or personal browsing, each with its own name, color and icon.
- The Space strip at the bottom of the sidebar scrolls sideways when you have many Spaces.
- Reorder Spaces by dragging. ⌃1 to ⌃9 follow that order.

**Browsing**
- Command bar (⌘T) for new pages, and ⌘L to edit the current address.
- Peek: shift-click a link to preview it over the current page without opening a new tab.
- Find on Page with match counts, and page zoom from 25 % to 500 %.
- Pop-ups only open after a click. Unrequested pop-ups are blocked, and Saiyan tells you when it blocks one.
- Before you close a tab, a window or the app, Saiyan checks for unsaved form input and asks before discarding it.

**Privacy and safety**
- Built-in ad and tracker blocking, with a per-site switch when a site needs it.
- Sites must ask before using your camera, microphone, location, Bluetooth or passkeys. Saiyan asks you first, then macOS asks for its own permission.
- Downloads wait for your approval. Nothing is written to disk until you click Download, and Library ▸ Downloads shows progress and finished files.
- Your browsing data stays on your Mac. There is no Saiyan account and no sync in this preview.

**Library**
- Downloads, with progress, cancel, Open and Show in Finder.
- Notes: plain Markdown files.
- Easels: freeform boards for text, sticky notes and shapes.
- Archived Tabs: tabs Saiyan put away for you, ready to reopen.

**Optional AI assistant**
- Ask on Page answers questions about the page you are reading.
- It stays off until you add your own key for OpenRouter, OpenAI or Anthropic in Settings. Keys are stored in the macOS Keychain.
- Saiyan shows you each request and waits for your approval before anything leaves the Mac.

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| New tab or command bar | ⌘T |
| Edit the current address | ⌘L |
| Back, forward | ⌘[ , ⌘] |
| Reload, stop | ⌘R , ⌘. |
| Find on Page, next match, previous match | ⌘F , ⌘G , ⇧⌘G |
| Zoom in, zoom out, actual size | ⌘= , ⌘- , ⌘0 |
| Close tab | ⌘W |
| Close window | ⇧⌘W |
| Show or hide the sidebar | ⌘S |
| Library | ⇧⌘L |
| Switch to Space 1 to 9 | ⌃1 to ⌃9 |
| Previous or next Space | ⌥⌘← , ⌥⌘→ |
| New Note, New Easel | ⌃⌘N , ⌃⌘E |
| Settings | ⌘, |

## Your data

Saiyan keeps everything in one folder in your user Library:

`~/Library/Application Support/Saiyan`

It holds your Spaces and tabs, Notes, Easels, settings, download history, content blocking lists and Chromium's own website data (cookies and cache). Files you download go to the `Downloads` folder inside it.

Network traffic comes from the sites you visit. In addition, Saiyan refreshes its ad and tracker blocking lists, and Chromium runs its standard background services, such as Safe Browsing updates. The AI assistant only connects when you have set it up and approved a request.

## Uninstall

1. Quit Saiyan.
2. Move **Saiyan.app** from Applications to the Trash.
3. To remove your data as well, delete `~/Library/Application Support/Saiyan`. If you added AI keys, remove the Saiyan entries in Keychain Access.

## Verify your download

Each release lists the SHA-256 checksum of its zip. In Terminal:

```sh
shasum -a 256 ~/Downloads/Saiyan-macOS-arm64.zip
```

After installing, you can confirm the signature and notarization:

```sh
spctl -a -vv /Applications/Saiyan.app
# expected: accepted, source=Notarized Developer ID,
#           origin=Developer ID Application: Gokhan Guney (GM3SRSD642)
xcrun stapler validate /Applications/Saiyan.app
```

## Known limitations of this preview

Saiyan is under active development. This preview does not yet include:

- Browser extensions.
- Sync between devices, or Saiyan accounts.
- Private (incognito) windows.
- Pausing and resuming downloads.
- Automatic updates. New versions are published on the Releases page.
- Support for Intel Macs or macOS versions earlier than 14.

## Information for reviewers

- **Learn more and download:** this page and the [Releases page](https://github.com/UltraInstinct0x/saiyan-releases/releases).
- **Direct download:** [Saiyan-macOS-arm64.zip](https://github.com/UltraInstinct0x/saiyan-releases/releases/latest/download/Saiyan-macOS-arm64.zip)
- **Mac App Store:** Saiyan is not on the Mac App Store. It is distributed directly, signed with Developer ID and notarized.
- **Accounts and evaluation credentials:** none are needed. The app downloads, installs and browses without signing in to anything.
- **Bundle identifier:** `dev.supersaiyan.saiyan`, team `GM3SRSD642`.
- The five minute tour above covers the main features.

## Feedback

Found a bug or have a question? [Open an issue](https://github.com/UltraInstinct0x/saiyan-releases/issues). Please include your macOS version, the Saiyan version from Saiyan ▸ About Saiyan, and the steps that lead to the problem.

## Open source notices

Saiyan uses the [Chromium Embedded Framework](https://bitbucket.org/chromiumembedded/cef) and [Chromium](https://www.chromium.org/). Their licenses and credits ship inside the app, in `Saiyan.app/Contents/Resources/CEF` (`LICENSE.txt` and `CREDITS.html`). Notices for the content blocking components are in `Saiyan.app/Contents/Resources/Notices`.

Chromium is a trademark of Google LLC. Saiyan is not affiliated with or endorsed by Google or The Browser Company.
