# t3code-transparent

**An unofficial fork of [T3 Code](https://github.com/pingdotgg/t3code) with a see-through window on Linux.** It is not affiliated with or endorsed by T3 Tools, Inc.

![Turning on the transparent window, then restarting](https://raw.githubusercontent.com/Colon101/t3code-transparent/media/transparent-window/transparent-window.gif)

[Watch the full recording](https://github.com/Colon101/t3code-transparent/blob/media/transparent-window/transparent-window.mp4)

## What is different

One new setting: **Settings → Labs → Transparent window**. It is off by default and applies after a restart.

- Your desktop shows through the sidebar, the chat and the loading screen.
- Settings, menus, the message box and side panels stay solid, so text is easy to read.
- It works with light and dark themes, and with chats opened in their own window.

| Dark                                                                                                           | Light                                                                                                            |
| -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| ![Dark](https://raw.githubusercontent.com/Colon101/t3code-transparent/media/transparent-window/after-dark.png) | ![Light](https://raw.githubusercontent.com/Colon101/t3code-transparent/media/transparent-window/after-light.png) |

## Run it

There are no downloads, so you build it yourself. You need Linux, git and [Vite+](https://viteplus.dev/guide/).

```sh
git clone https://github.com/Colon101/t3code-transparent.git
cd t3code-transparent
vp i
vp run build:desktop
```

Start it with its own data folder, so it stays apart from a normal T3 Code install:

```sh
T3CODE_HOME=~/.t3-transparent XDG_CONFIG_HOME=~/.t3-transparent/config vp run start:desktop
```

Tools that keep their sign-in in `~/.config`, such as the GitHub CLI, will look signed out in this copy.

Then turn on **Transparent window**, close the app and start it again.

## Make it more or less see-through

Add this to a theme in **Settings → Appearance → Create theme → Custom CSS**. The default is `80%`; lower is clearer.

```css
html[data-window-transparent] {
  --window-opacity: 60%;
}
```

## Blur

Blur comes from your desktop, not from the app. On Hyprland, the setting is `decoration.blur`.

## Known limits

- The window's close button disappears on Hyprland while transparency is on. Use your desktop's shortcut to close it.
- Tested on Hyprland only. GNOME, KDE and X11 are untested.
- macOS and Windows do not get the setting.

## Everything else

The rest is T3 Code. See its [README](https://github.com/pingdotgg/t3code#readme) and the [docs](./docs/README.md). Please do not report problems with this fork to the T3 Code team.

The source code is under the [MIT License](./LICENSE). T3 Code's name and logos belong to T3 Tools, Inc.; see [TRADEMARK.md](./TRADEMARK.md).
