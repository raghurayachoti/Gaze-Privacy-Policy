# Privacy Policy for Gaze (SpeedRead Extension)

**Last updated: August 12, 2026**

This Privacy Policy describes how the Gaze Chrome Extension ("Gaze", "the
Extension", "we", "us") handles information. Gaze is built to run entirely
on your device — there is no company server, and nothing you read or
configure is transmitted to us.

## 1. Information We Collect

Gaze does **not** collect, transmit, sell, or share any personal
information, browsing history, or page content with us or any third party.
We do not operate a backend server, and the Extension makes no network
requests of any kind.

The only data the Extension handles is stored locally by your browser,
using the Chrome `storage` API:

- **Reader settings** (words-per-minute, font, display preferences, and
  similar options), saved via `chrome.storage.sync`.
- **Reading progress** (your position in an article, so you can resume
  later), saved per-page via `chrome.storage.local`.
- **Saved clips/highlights** — text you explicitly choose to save while
  reading, saved via `chrome.storage.local`.
- **Selected text for launch** — when you right-click selected text and
  choose "Read in Gaze," that text is passed directly to the reader on the
  same page. It is not recorded anywhere unless you separately save it as
  a clip.
- **Exporting or sending highlights to Obsidian** — downloading your saved
  clips (Markdown, Text, JSON, or CSV) builds the file entirely on your
  device and hands it to your browser's own download mechanism; "Send to
  Obsidian" builds an `obsidian://` link and hands it to your operating
  system, which opens it in the Obsidian desktop app already installed on
  your computer. Neither action makes a network request — there is no
  Obsidian server involved, and nothing is uploaded anywhere.

None of the above ever leaves your device to a server we control. If you
are signed into Chrome with sync enabled, `chrome.storage.sync` data is
synced by Google across your own devices as part of your Google Account —
that transfer is governed by Google's own privacy policy, not ours; we
have no access to it.

## 2. How We Use Information

Because nothing is sent to us, there is nothing for us to use, analyze, or
monetize. Locally stored data exists solely so the Extension can restore
your settings and reading position the next time you use it.

## 3. Permissions We Request, and Why

Most permissions below are granted automatically when you install Gaze. One
— broad access to read page addresses — is **optional and off by default**;
Gaze only asks for it if you turn on a specific setting, and Chrome shows
its own permission prompt when it does.

| Permission | Purpose |
|---|---|
| `storage` | Save your settings, reading progress, and clips on your device (see Section 1). |
| `contextMenus` | Add the "Read in Gaze" right-click option on selected text. |
| `activeTab` | Let the reader overlay run on the current tab only when you explicitly launch it — toolbar icon, right-click menu, or the `Alt+R` shortcut. This access is temporary and tied to that action; Gaze cannot read a tab you haven't launched it on. |
| `scripting` | Load Gaze's own reader code into the current tab at the moment you launch it (or, only if you enable the optional setting below, on every page you visit). This does not let Gaze read or transmit page content off your device. |
| Host permissions (`http://*/*`, `https://*/*`) — **optional, off by default** | Only requested if you turn on **Settings → Toolbar → Automatic Compatibility Badge**, which shows a green/red badge on the toolbar icon for every page before you click anything. Turning it on triggers Chrome's own permission prompt the first time; declining leaves Gaze running exactly as it does by default. Per Chrome's own permission model, turning the setting off and back on afterward usually won't show that prompt again, since Chrome doesn't re-ask for something you already approved — you'll only see it again if you separately revoke Gaze's site access from `chrome://extensions`. Whether or not this setting is on, Gaze does not read or transmit page content anywhere off your device. |

## 4. Data Sharing and Third Parties

We do not share data with third parties because we do not collect any.
Gaze includes one vendored, offline library (`compromise.min.js`, a
part-of-speech tagger) that runs locally in your browser for phrase
detection — it is not a service, makes no network calls, and receives no
data from you.

Exporting your highlights, or using "Send to Obsidian" (see Section 1), is
not third-party sharing in the sense this section means: both are local
hand-offs you trigger yourself — a file your browser downloads, or a link
your operating system opens in the Obsidian app already on your computer —
not a transmission to any company's server. Obsidian itself never receives
anything from Gaze over the network, because there is no network step.

## 5. Data Retention and Deletion

Locally stored data persists in your browser until you delete it —
either through Chrome's extension storage tools, by clearing site/extension
data, or by uninstalling the Extension, which removes all `chrome.storage`
data associated with it.

## 6. Children's Privacy

Gaze does not knowingly collect information from anyone, including
children, because it does not collect information from anyone at all.

## 7. Changes to This Policy

If this policy changes — for example, if a future version of Gaze adds a
feature that does communicate with a server — we will update this
document and the "Last updated" date above before that feature ships.

## 8. Contact Us

Questions about this policy can be sent to: **gaze.reader@gmail.com**
