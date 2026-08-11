# Privacy Policy for Gaze (SpeedRead Extension)

**Last updated: August 11, 2026**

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

| Permission | Purpose |
|---|---|
| `storage` | Save your settings, reading progress, and clips on your device (see Section 1). |
| `contextMenus` | Add the "Read in Gaze" right-click option on selected text. |
| Host permissions (`http://*/*`, `https://*/*`) | Let the reader overlay run on the pages you choose to use it on, and let the toolbar icon show whether a page is compatible. Gaze does not read or transmit page content anywhere off your device. |

## 4. Data Sharing and Third Parties

We do not share data with third parties because we do not collect any.
Gaze includes one vendored, offline library (`compromise.min.js`, a
part-of-speech tagger) that runs locally in your browser for phrase
detection — it is not a service, makes no network calls, and receives no
data from you.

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
