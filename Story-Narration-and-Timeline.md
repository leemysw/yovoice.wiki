“Story narration” is built for audiobooks, radio dramas and video voice-overs: split subtitles or a script into individual lines, assign a speaker to each line, generate them one by one, then edit, add music and export on a multitrack timeline.

## Import lines

After choosing New project › Story narration, use “Import subtitles”. You can also import a subtitle file directly with “Import a file to voice” in the New menu. Or skip importing and type lines one at a time with “Add line”.

| Supported formats | Limits |
| --- | --- |
| SRT, VTT, ASS/SSA | Up to 2 MB, 2000 lines, 100 speakers, 12000 characters |

- Supported encodings: UTF-8, UTF-16 with BOM, and common Chinese encodings such as GBK/GB18030. If a file still fails to load, save it as UTF-8 and import again.
- **Speakers come only from names explicitly marked in the subtitles**: ASS/SSA uses the Name (Actor) field, not the style name; VTT uses `<v Name>` tags. SRT has no speaker information, so every line goes to a single speaker and you assign them by hand. yovoice does not guess speakers from what the lines say.

> TXT and Markdown can also be imported with “Import a file to voice”, but they create a regular speech generation project and are not split into multi-character lines. See [[Speech Generation|Speech-Generation]].

### Import a whole novel (coming in the next release)

For audiobooks, you can import an entire novel: click “Import book” in the story narration page header.

1. Choose a TXT, Markdown or EPUB file (text up to 16 MB, EPUB up to 32 MB; DRM-protected EPUBs can't be read) and tick the chapters you want to voice.
2. In “Cast roles and voices”, review the narrator and the detected characters. yovoice splits narration from dialogue using quotation marks and phrases like “X said”, identifies speakers, and picks voices from your sound library automatically; you can preview and change each one.
3. With an [[AI service|AI-Services-and-Local-API]] set up, click “Cast with AI” to fill in speakers for unattributed dialogue and cast voices by each character's gender, age and traits.
4. Click “Create N projects”: each chapter becomes a story narration project, and chapters longer than one project allows are split into parts automatically.

Automatic detection is only a starting point; you can still change the speaker line by line afterwards.

## Assign speakers

- Click “Speaker settings” to manage the characters in this project. New projects start with one “Narrator”; use “Add speaker” to add more (up to 100).
- Each speaker can use the “Default voice”, “Saved character settings” (see [[Characters and Sound Library|Characters-and-Sound-Library]]) or a “Custom voice”. The setting applies to all of that speaker's lines.
- Pick the speaker for each line in the line list. “Add line” inherits the speaker of the previous line.
- When a character has several performances (for example calm and excited), each line can use a different one.

## Generate

yovoice goes through the lines in order and generates a **separate audio clip** for each one in its speaker's voice, placing them on the timeline one after another.

> Generated clips are not automatically aligned to the original subtitle timing. If you need to hit specific timings, adjust them by hand on the timeline.

The timeline marks each clip's status: “Not generated”, “Needs update” (the line or settings have changed) or “Generation failed”. You can “Regenerate clip” for a single clip.

## Timeline editing

The timeline supports up to 32 tracks, 2000 clips and 24 hours in total. Common actions are in the “Edit menu” (the “…” button in the toolbar, or right-click a clip):

| To do this | Do this |
| --- | --- |
| Cut a clip in two | Select it and use “Split clip” at the playhead |
| Move | Drag the clip to change its time, or drag it to another track |
| Keep only part of a clip | Set the in point and out point (“Trim range”) |
| Delete and let later clips fill the gap | “Ripple delete” |
| Hear only one track | “Solo”; to silence one, “Mute” |
| Prevent accidental edits | “Lock track” |
| Add background music | Add a track, then “Upload audio” (WAV, MP3, FLAC, M4A, OGG, etc., up to 1 hour each) |
| Lower background music under dialogue automatically | Turn on “Duck under dialogue” in the track settings |
| Even out character volumes | “Balance role levels” |
| Align precisely | Turn on “Snap” |

> To use a “Music generation” or “Score generation” result as background music, first export that version as audio in its project, then upload it to the timeline.

When previewing, use “Play selection”, or “Play with context” to check that it flows with what comes before and after.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play / pause |
| ⌘/Ctrl + C, ⌘/Ctrl + V | Copy, paste clips |
| ⌘/Ctrl + D | Duplicate |
| ⌘/Ctrl + I | Split clip |
| Delete | Delete clip |
| Shift + Delete | Ripple delete |
| ⌘/Ctrl + Z | Undo |
| ⌘/Ctrl + Shift + Z or Ctrl + Y | Redo |
| Home / End | Jump to start / end |

## Export

- **Export timeline**: WAV · 24 kHz · mono, up to 1 hour. “Export scope” can be all tracks, the selected range, a single track, or only one speaker's lines (handy for delivering radio dramas per character). You'll be warned if peaks exceed 0 dBFS; turning on “Prevent clipping” is recommended.
- **Export subtitles** (coming in the next release): in “Export timeline”, set the format to “SRT subtitles” or “WebVTT subtitles”. Each voiced clip becomes one subtitle, timed by the clip's actual position on the timeline (including trims). The export scope works the same way — all tracks, selected range, a single track or one speaker — and you can tick “Include speaker names”. Handy for adding subtitles that match the audio to a video.
- **Export project** (desktop app only): choose “Export project” in the Edit menu to bundle the lines, timeline, audio used, voices and characters into a `.yovoice` file, for backup or to continue on another computer. Open it with “Import project” in the New menu. Each project can be up to 500 MB; back up long works chapter by chapter.
