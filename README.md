# Kyoro-chan no Prikura Daisakusen (PS1) English translation v1.0

An unofficial fan translation patch for **Kyoro-chan's Purikura Mission** (Kyoro-chan no Prikura Daisakusen / キョロちゃんのプリクラ大作戦).
It contains only the changes to the game's files, not the game. You need your own copy of
**Kyoro-chan no Prikura Daisakusen (Japan)** (SLPS-01692), the Redump version.

Kyoro-chan's Purikura Mission is a side-scrolling platform game from Tomy, released in Japan in 1999 for the PlayStation. It stars Kyoro-chan, the big-beaked bird from the boxes of Morinaga's Chocoball sweets, who loves purikura, the photo-sticker booths. Fifteen stages in five areas lead from a jungle and an amusement park to the Land of Sweets, the Snow Country and the sea, and every stage hides photo booths, sticker frames and three bonus mini-games. This release has the full game in English.

Kyoro-chan collects all kinds of things, and today, as always, Kyoro-chan is after the legendary Golden Kyoro-chan Purikura. Coins go into a photo booth, and out of it come a Cashew, an Acorn, a fried bean, a Pistachio and a Giant Corn. The Nut Gang lives inside the booths and does not want to be disturbed. So Kyoro-chan sets off through five areas of three stages each to fill the sticker album with Purikura, squawking at Mike the microphone for hints and pecking, kicking and stomping the nuts that get in the way.

**[Download the patch (v1.0)](https://github.com/suddenlythis/kyoro-chan-prikura-daisakusen-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the English prompt and the English credit above the copyright line.">
</p>

## Progress

Version 1.0: the whole game in English, from the hint boxes and the photo booth to the menus, the pictures with text and subtitles for every movie.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font drawn in the style of the game's own lettering, with the icons for buttons and items kept in the text |
| Story and hints | Done | Every hint box and sign in the fifteen stages, the Area cards and the photo-booth operator |
| Menus and system text | Done | The title prompt, the Options screen, the pause menu, the mini-game menus and rules, the album, save and load, and the memory card and PocketStation messages |
| Pictures with text | Done | The Options ring, the album and stage-clear screens, the Area labels, the HUD words and the mini-game screens |
| Purikura frames | Done | The twelve sticker frames that carried Japanese words |
| Movies | Done | English subtitles for the opening, the five area intros and the ending movies, with the Japanese caption cards replaced |
| Tested on | PCSX-Redux and DuckStation | |

## About the game

| | |
|---|---|
| Released | 11 February 1999, Japan only |
| Genre | Platformer |
| Players | 1 |
| Publisher | Tomy |
| Developer | Tomy |
| Platform | PS1 |
| Product code | SLPS-01692 |

It was never released outside Japan.

Kyoro-chan collects all kinds of things, and today, as always, Kyoro-chan is after the legendary Golden Kyoro-chan Purikura. Coins go into a photo booth, and out of it come a Cashew, an Acorn, a fried bean, a Pistachio and a Giant Corn. The Nut Gang lives inside the booths and does not want to be disturbed. So Kyoro-chan sets off through five areas of three stages each to fill the sticker album with Purikura, squawking at Mike the microphone for hints and pecking, kicking and stomping the nuts that get in the way.

## Screenshots

| | |
|---|---|
| ![The opening movie, with English subtitles.](screenshots/02_opening_movie.png) | ![The narrator introduces the Nut Gang.](screenshots/03_opening_nut_gang.png) |
| ![The Area 1 card.](screenshots/04_area_card.png) | ![The first hint box in Area 1, with the game's button and item icons in the text.](screenshots/05_first_hint.png) |
| ![Mike, the microphone, explains what he is for.](screenshots/06_mike_hint.png) | ![The pause menu.](screenshots/07_pause_menu.png) |
| ![Kyoro-chan at a photo booth, with a Cashew on the way.](screenshots/08_stage.png) | ![The hint that explains how to enter a photo booth.](screenshots/09_booth_hint.png) |
| ![Inside the booth: picking a frame.](screenshots/10_booth_frame.png) | ![Setting Kyoro-chan's pose for the picture.](screenshots/11_booth_pose.png) |
| ![The choice box after a picture is taken.](screenshots/12_album_prompt.png) | ![The album page with the new Purikura.](screenshots/13_album.png) |
| ![The Options screen, with the ring text redrawn in English.](screenshots/14_options.png) | ![The mini-game menu.](screenshots/15_minigame_menu.png) |
| ![The rules of Ball Catch.](screenshots/16_minigame_rules.png) | ![Ball Catch in play.](screenshots/17_ball_catch.png) |
| ![The album from the title menu, with Area 1 and Stage 1 redrawn.](screenshots/18_album_screen.png) |   |

## How to patch

Short version: patch your `Kyoro-chan no Prikura Daisakusen (Japan).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- The game is a bright platformer for children and the English keeps to that. Short sentences, a friendly coach in the hint boxes and a cheeky photo-booth operator.
- Kyoro-chan's squawk is written as kweh. It is used only where the Japanese line ends in the bird's own cry.
- Purikura is kept as the name of the stickers, as the game itself spells it. The machines are called photo booths.
- The nuts keep their snack names: Cashew, Pistachio, Acorn, Giant Corn and fried beans.

## What is in English

- Every hint box, tutorial sign and secret-room page in the fifteen stages.
- The photo-booth operator's instructions and the choice boxes.
- The title prompt, the Options screen, the pause menu, the mini-game menus and rules.
- The album, the stage-clear page, the Area cards and the save and load prompts.
- The memory card and PocketStation messages, and the save titles on the memory card.
- The HUD words, the Area and Stage labels and the mini-game screens.
- Twelve Purikura sticker frames that had Japanese words on them.
- English subtitles for the opening movie, the five area intros and the ending movies.
- The caption cards inside the movies, redrawn in English.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- The game read its text as 16-bit codes with one 12-pixel cell per character. The patch reads one byte per letter and draws a proportional English font in the game's own style.
- The English text is stored in the space the Japanese text took, and the pointers to it were rewritten.
- The pictures with text listed above were redrawn in English in the style of the original.
- The words the game builds from letter tiles, such as the pause menu and the mini-game menus, were redrawn as whole English words and the sprite records that place them were changed.
- Twelve Purikura frames were redrawn with English words.
- The movies with speech have English subtitles burned into the picture, and their Japanese caption cards were painted over with English ones. The sound is unchanged.
- The save titles on the memory card and the PocketStation are in English.
- The title screen has the English credit above the copyright line, in the same lettering.

## Not translated

- The title logo, which is the game's own artwork. The prompt under it and the credit are in English.
- The voices. The movies are spoken in Japanese, with the English in subtitles.
- The staff roll at the end, which names the Japanese team.
- Signs and banners that are part of the scenery in the stages and the movies, and a comic sound-effect card in the Area 4 intro movie.
- A few decorative Japanese words inside some of the Purikura frames.
- The PocketStation mini-game program.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English, with subtitles for the movies. |

---

This is an unofficial, non-commercial fan work. Kyoro-chan's Purikura Mission and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
