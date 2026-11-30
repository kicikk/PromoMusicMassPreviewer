# Changelog

Newest first. Download: [latest release](https://github.com/kicikk/PromoMusicMassPreviewer/releases/latest).

## v20261130_b6.4 - 2026-11-30

- **Choose where YES puts the file.** New **YES ->** row in the panel, under the rating
  buttons: the `selected` subfolder (default), **any folder you pick** (e.g. your DJ library
  or another drive), or **Don't move**. The chosen folder is remembered.
- If that folder is unavailable (e.g. an unplugged drive), the file stays where it is, the
  YES mark is still saved and you get a message.
- **Auto-cull is now called Auto-mode.** Same switch, same behaviour; hover over it for
  a short description. Stream Deck buttons and settings keep working unchanged.
- Pressing YES again on a track that is already in the target folder no longer renames it
  to "Track (1)".

## v20261117_b6.3 - 2026-11-17

- **BPM and key for every track**, e.g. `124 BPM  5A` (Camelot), in the panel, the corner
  overlay and the ratings CSV (new `bpm` and `key` columns). Measured in the same analysis
  as the intro/drop detection, from the same decoded audio - no extra pass over the file.
- BPM is reliable for club music. The key is an estimate: the root note is usually right,
  but major and minor of the same root can get swapped in bass-heavy tracks - see "BPM and
  key" in the manual.
- Tracks analysed by an earlier version are analysed again once, when they are played.

## v20261108_b6.2 - 2026-11-08

- **NO now moves the file to the `to_delete` subfolder right away by default**, as the
  manual describes. On a fresh install it only marked the track, so "Purge deleted" had
  nothing to remove. Nothing is lost: files in `to_delete` can be moved back until you
  press "Purge deleted". If you already ran an earlier version, your saved setting stays -
  set `"delete_on_no": true` in `config.json` to get the new behaviour.
- macOS (beta): moving and purging files is now tested on a real build.

## v20261107_b6.1 - 2026-11-07

- macOS (beta): fixed the app quitting right after start (the icon only bounced in
  the Dock). The global hotkey listener read the keyboard layout outside the main
  thread, which macOS 14 and newer does not allow.
- macOS: readable buttons and larger text in the activation window.
- If the program does not start, it now writes `startup.log`, which helps find the
  cause - see "If the app does not start" in [MAC.md](https://github.com/kicikk/PromoMusicMassPreviewer/blob/main/MAC.md).

## v20261106_b6.0 - 2026-11-06

First public release.

- Windows 10/11, 64-bit, a single exe - no installation. The version is part of the
  file name.
- Free 3-day trial, then a free activation key for your computer - see
  [Activation](https://github.com/kicikk/PromoMusicMassPreviewer#activation).
- Smart skip through each track with drop protection, four scan modes, waveform,
  global hotkeys, "now playing" overlay, Auto-cull and Stream Deck control.
- Spotify mode (Premium): an artist's whole discography, an album or a playlist,
  previewed and rated like files.
- English and Polish interface.
- macOS version (beta, added 2026-11-07): `.dmg` for Apple Silicon and for Intel,
  macOS 11 or newer - see [MAC.md](https://github.com/kicikk/PromoMusicMassPreviewer/blob/main/MAC.md).
