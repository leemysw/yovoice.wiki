“Music generation” creates songs or instrumentals from a **style description** and **lyrics**. It requires inference core v0.9.1 or later and plenty of video memory: 12 GB or more of VRAM is recommended, or Apple Silicon with 16 GB or more of memory.

## Choose a model

| Model | What it does | Length |
| --- | --- | --- |
| ACE-Step 1.5 Turbo | Songs or instrumentals | Auto, or 10–300 seconds |
| ACE-Step 1.5 XL Turbo | Same, larger model with higher quality | Same |
| YuE2 3B | Songs with vocals only; lyrics are required | Set by the lyrics (sung section by section) |

YuE2 weights are for non-commercial use only.

## Write the style (required)

The style is a description plus a few tags, 1–512 characters, for example:

```
city pop, warm synths, chill, female vocals
```

- **Style Presets**: apply a proven style combination in one click: City Pop, Lo-Fi, Folk, Electronic, Chinese, Romantic, Hip Hop, Rock.
- **Fine-tune elements**: pick tags grouped by Genre, Mood, Instruments and Vocals. Hover over a tag to see what it means.
- All built-in tags are in English, and English is recommended for custom tags too.

## Write lyrics

- Mark sections with `[intro]`, `[verse]`, `[pre-chorus]`, `[chorus]`, `[bridge]`, `[outro]`. Use “Insert section” to add them quickly.
- Up to 4000 characters. With empty lyrics, ACE-Step hums freely; YuE2 requires lyrics.
- “Vocal language” must match the lyrics. There are 11 options: Mandarin, Cantonese, English, Japanese, Korean, Spanish, French, German, Portuguese, Russian, Italian. Not needed for YuE2.
- Choose “Instrumental” under “Lyrics mode” to generate backing music from the style only. Your lyrics are kept, and you can keep editing them after switching back to “With lyrics”. YuE2 does not have this option.

Not sure where to start? Click “Try an example”. With [[AI services|AI-Services-and-Local-API]] configured, you can also let AI write it: describe the song in one sentence in the input bar at the top of the editor and click “Write”. AI writes the style and lyrics in the background (and gives the project a title if you haven't renamed it yet). Then click “Apply” to replace the current content, or “Discard”. With “Instrumental” selected, AI writes only the style and sections.

## Advanced settings

- Duration: quick options are Auto, 0:30, 1:00, 2:00, 3:00, or enter an exact value of 10–300 seconds.
- Tempo (30–300 BPM), key and time signature: chosen by the model by default, or set them yourself.
- Sampling steps: 1–20, default 8. More steps are slower.
- Random seed: can be fixed.
- YuE2 only supports setting the random seed.

## Now playing and lyric sync

Click “Now playing” on the player, or the record icon of a version in the version list, to open the Now playing page, which plays full-screen and shows lyrics line by line.

- yovoice **automatically places** each lyric line based on where vocals occur in the audio. If no vocals are detected, it estimates from the song's length.
- For more precise placement, click “Sync lyrics”: press `↓` or Enter, or click “Next line”, as each line starts being sung. Press Backspace to undo the last line, or “Cancel sync”. The sync is saved with the version, and you can “Sync again” or “Clear sync”.
- Click a lyric line to play from that line.
- Space plays / pauses; ← / → rewinds / fast-forwards.

## Versions

Every generation is a version. Compare them in the history page, and for a version you like, use “Reuse this take's style and lyrics” to keep refining from it.

> Continuation, covers, partial repainting and stem separation are not available yet.
