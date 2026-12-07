# Songleton

A native macOS companion for Spotify and Apple Music. It puts the current track in the menu bar, adds screen-edge gestures, and has a mini player and a full-screen Ambient Mode. It controls the player you already use.

## Install

```bash
brew tap burak-bilgen/tap
```

```bash
brew install --cask songleton
```

Or download the signed and notarized [Songleton.dmg](https://github.com/burak-bilgen/Songleton/releases/latest/download/Songleton.dmg) ([checksum](https://github.com/burak-bilgen/Songleton/releases/latest/download/Songleton.dmg.sha256)).

## Screenshots

![Mini player, hover panel and menu bar](assets/screenshots/1.png)
![Mini player snap guides](assets/screenshots/2.png)
![Ambient Mode](assets/screenshots/3.png)
![Ambient Mode with synced lyrics](assets/screenshots/4.png)

## Features

- **Menu bar:** track title with previous and next; appears only when something is playing
- **Hover panel:** artwork, shuffle, repeat, volume and settings
- **Mini player:** draggable, snaps to eight positions, never takes focus
- **Track notification:** appears from the screen edge you choose
- **Ambient Mode:** Vinyl, Cassette and Glass themes, synced lyrics, sleep timer
- Turkish and English, VoiceOver and Reduce Motion support

## Controls

| Action | Result |
|---|---|
| Click the track title | Play or pause |
| Hover the title | Open the panel |
| Right-click the title | Ambient Mode |
| Option-right-click the title | Settings and Quit |
| Hold at the left / right screen edge | Previous / next |
| Hold at the top edge | Play or pause |
| Command + Option and drag vertically | Volume |

In Ambient Mode: Space plays or pauses, arrows change track and volume, L toggles lyrics, T changes theme, Esc exits.

## Requirements

- macOS 14 or later, Intel or Apple Silicon
- Spotify or Apple Music
- Automation permission to control the player, Accessibility permission for gestures

## Privacy

- Playback control uses macOS Apple Events with your permission.
- Songleton does not ask you to create an account.
- It has no analytics, advertising, tracking, or listening-history upload.
- Artwork comes from the active player or its artwork URL.
- Lyrics are fetched from [LRCLIB](https://lrclib.net/) using only the current track, artist, album, and duration needed for lookup.
- Passwords, player credentials, local files, and listening history are never uploaded.

## Requirements

- macOS 14 or newer.
- Spotify and/or Apple Music installed.
- Automation permission for every player Songleton should control.
- Accessibility permission for global gestures.
- Internet access only when lyrics need to be fetched from LRCLIB.

## Development

```bash
make
```

builds the Debug app and launches it. `make test` runs the tests and `make quality` runs every check. The three menu bar items depend on their AppKit creation order, so test on a real menu bar before changing it. Release steps are in [RELEASING.md](RELEASING.md).

## License

[MIT](LICENSE). The bundled Audiowide typeface is under the [SIL Open Font License 1.1](https://openfontlicense.org/).
