“Music generation” creates songs or instrumentals from a **style description** and **lyrics**. It requires inference core v0.9.1 or later and plenty of video memory: 12 GB or more of VRAM is recommended, or Apple Silicon with 16 GB or more of memory.

## Choose a model

| Model | What it does | Length |
| --- | --- | --- |
| ACE-Step 1.5 Turbo | Songs or instrumentals | Auto, or 10–300 seconds |
| ACE-Step 1.5 XL Turbo | Same, larger model with higher quality | Same |
| YuE2 3B | Songs with vocals (lyrics required), or instrumentals played from a melody score | Set by the lyrics or the melody score (sung section by section) |

YuE2 weights are for non-commercial use only.

The “Music generation” page in the sidebar has two tabs at the top: “Music generation” lists song projects and “Score generation” lists soundtracks rendered from a score — see [[Score Generation|Score-Generation]].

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
- Choose “Instrumental” under “Lyrics mode” to generate backing music from the style only. Your lyrics are kept, and you can keep editing them after switching back to “With lyrics”. With YuE2, an instrumental starts from a melody score; see below.

Not sure where to start? Click “Try an example”. With [[AI services|AI-Services-and-Local-API]] configured, you can also let the [Ocho assistant](AI-Services-and-Local-API#ocho-assistant) write it: press ⌘J (Ctrl+J on Windows) to open Ocho and describe the song in one sentence. Ocho writes the style, lyrics and title straight into the current project, picking a song form that suits the style; if you want changes, just keep talking. Since v0.3.0 the editor no longer has its own “Write” input bar.

## YuE2 melody score, instrumentals and covers (since v0.3.0)

With YuE2, a “Melody score” section appears under the lyrics, so you can settle the tune before generating the whole song:

1. Once the style and lyrics are filled in, click “Write melody score”: YuE2 writes the vocal melody and chords for your lyrics (no singing yet).
2. Review and edit it in the “Tracks”, “Staff” or “ABC” view: “Listen” renders it with a sound font while the notes light up (download one in Settings › Score sound fonts first), change the tempo, “Keep melody only”, “Import .abc” or “Export .abc”, and undo a change you don't like. You can also open Ocho and describe a change in one sentence.
3. Click “Generate from score”: “with chords” follows the score closely; “melody only” keeps the tune and arranges the accompaniment freely. Set “Generation” to “Free” to skip the score and generate the whole song directly.

**Instrumentals**: choose “Instrumental” under “Lyrics mode”. YuE2 writes a score first, then gives the vocal melody to instruments, keeping the chords, tempo and key. Lyrics are optional; section markers such as `[verse]` and `[chorus]` shape the structure. An existing score can be converted with “Give melody to instruments” in the score actions menu.

**Covers**: in the melody score, click “Extract from a song” and pick a song up to 10 minutes long. yovoice transcribes its melody (dropping the original chords), and YuE2 re-sings it in your style with your lyrics. This needs the SheetSage2 model from Settings › Music models.

Each version keeps the score it used, and “Reuse this take's style and lyrics” restores it too.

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
- “Export lyrics (LRC)” (since v0.3.0): save the lyrics with their timings as an LRC file — using your calibration, the vocal-based placement or the estimate — ready for any music player.
- Compare versions (since v0.3.0): when a project has several versions, click “Version N” at the top of the playback page to switch to another one without losing the playback position. Click “Back to version N” or press B to flip between the two and compare the same passage.
- Space plays / pauses; ← / → rewinds / fast-forwards.

## Versions

Every generation is a version. Compare them in the history page or on the playback page, and for a version you like, use “Reuse this take's style and lyrics” to keep refining from it.

> Continuation, partial repainting and stem separation are not available yet; for covers, see “YuE2 melody score, instrumentals and covers” above.
