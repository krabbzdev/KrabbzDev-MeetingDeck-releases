# Meeting Deck

**A small always-on-top button deck for Zoom and Microsoft Teams meetings on Windows.**
Mute, camera, raise hand, share, chat, people, thumbs up and leave: one click, or one hotkey,
whichever meeting you're in.

## [⬇ Download MeetingDeck.exe](https://github.com/krabbzdev/KrabbzDev-MeetingDeck-releases/releases/latest/download/MeetingDeck.exe)

Double-click it. The first time, it offers to **install for your Windows user** (`%LOCALAPPDATA%\Programs\MeetingDeck`, Start menu shortcut, no admin needed); after that you can delete the downloaded copy. It **updates itself**.
Windows SmartScreen may warn because the file isn't signed: click **More info → Run anyway**.

![Meeting Deck](screenshot.png)

If Meeting Deck saves you a few fumbles mid-meeting, you can [buy me a coffee](https://buymeacoffee.com/krabbzdev).

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/krabbzdev)

## What it does

- **Works with Zoom and Teams.** It finds your meeting even when it's behind other windows, sends the right
  shortcut, and puts you back where you were. Clicking the deck never takes focus from your work.
- **Shows what's on:** red **Muted**, green **Mic Live / Cam On / Sharing**, yellow **Hand Up**. The border glows
  when it finds a meeting.
- **Tray icon:** click the hand icon in the tray to show or hide the deck; right-click it for Settings, updates
  and **Quit**. The deck's ✕ hides it to the tray.
- **Minimize:** the **–** button (or double-click the title) shrinks the deck to just its title bar; **▢** brings it back.
  Hotkeys keep working.
- **Leave** needs two clicks, so you can't hang up by accident.
- **Hotkeys for every button**, so a macro key, mouse button or Stream Deck can press them.
- **Settings (⚙):** size slider (70–200%) with Normal / Large / Extra large presets, opacity, colors, Start with
  Windows and hotkeys. Drag the deck anywhere; it remembers.
- **Both apps open?** Click the Teams/Zoom badge to switch which meeting the deck drives.
- **Updates itself:** the footer shows your version and an **Update** button when a new one is out.

## Hotkeys

They work from any app. Change them with right-click → **Hotkeys…**. F13–F20 aren't on normal keyboards, so
they're ideal for macro pads and Stream Deck *Hotkey* actions.

| Button | Hotkey | Macro key |
| --- | --- | --- |
| Mute/Unmute | Ctrl+Alt+M | F13 |
| Cam On/Off | Ctrl+Alt+V | F14 |
| Raise/Lower hand | Ctrl+Alt+H | F15 |
| Share/Stop | Ctrl+Alt+S | F16 |
| Chat | Ctrl+Alt+C | F17 |
| People | Ctrl+Alt+P | F18 |
| Thumbs Up | Ctrl+Alt+T | F19 |
| Leave (press twice) | Ctrl+Alt+L | F20 |
| Show/hide deck | Ctrl+Alt+D | |

Every button works in both apps. Teams has no keyboard shortcut for Chat, People or reactions, so for those the
deck presses Teams' own buttons. A badge at the top says **Teams** or **Zoom**.

## Good to know

- Use the Zoom or Teams **desktop app**, not a browser tab.
- The deck reads the labels on Zoom's and Teams' own buttons to color its tiles; if a color looks wrong,
  the button still works.
- Settings are kept in `%APPDATA%\MeetingDeck`. It **starts with Windows** by default; untick that in Settings if you'd rather not.
- Every version is listed under [Releases](https://github.com/krabbzdev/KrabbzDev-MeetingDeck-releases/releases).

## License

Meeting Deck uses the [Meeting Deck Beer-Ware License](LICENSE). Use it, change it and share it however you like, as long as you keep the license notice and credit KrabbzDev. If you think it's worth it, you can buy me a beer.

Made by KrabbzDev.
