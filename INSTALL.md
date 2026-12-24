# Installing Kyoro-chan's Purikura Mission, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Kyoro-chan no Prikura Daisakusen (Japan)** (SLPS-01692), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Kyoro-chan no Prikura Daisakusen (Japan).bin` | 349,389,600 bytes | `458deec60afb6101fb95ed392b59bb9041c74e00` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images.

## What is in the zip

| File | What it is |
|---|---|
| `KyoroChanPrikuraDaisakusen-EN-v1.0.xdelta` | The patch |
| `Kyoro-chan no Prikura Daisakusen (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Kyoro-chan no Prikura Daisakusen (Japan).bin`
2. XDelta patch = `KyoroChanPrikuraDaisakusen-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Kyoro-chan no Prikura Daisakusen (English).bin`.

### With the command line

```
xdelta3 -d -s "Kyoro-chan no Prikura Daisakusen (Japan).bin" "KyoroChanPrikuraDaisakusen-EN-v1.0.xdelta" "Kyoro-chan no Prikura Daisakusen (English).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Kyoro-chan no Prikura Daisakusen (English).bin` | 349,389,600 bytes | `f19271bf15f8a157a305993881fb2504ab143174` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
