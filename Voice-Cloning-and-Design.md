yovoice gives you two ways to get a voice: **clone** a recording, or **design** a new voice from a text description.

## Prepare reference audio

The reference audio determines the cloned voice. Requirements:

- **1–60 seconds** long, file smaller than **20 MB**.
- One speaker only, clearly audible, no background music, as little noise as possible. For Breeze TTS 2, 5–15 seconds of clean speech is recommended.
- Common formats are supported, including WAV, MP3, M4A/AAC, FLAC, OGG/Opus, AIFF, WMA and WebM. Files are converted automatically on import.

Ways to add reference audio:

- “Import reference audio”: pick a file on your computer.
- “Record voice”: record straight from the microphone, up to 60 seconds.
- Click “Save as reference audio” on a generated result: handy for locking in a designed voice you like (see below).

After importing, you can “Crop” the clip to keep only the cleanest part and save it as a new voice.

### When you need a transcript

The “transcript” is what is actually said in the reference audio. It must match word for word, including any repeated words:

- **Required**: VoxCPM2 fine clone, OmniVoice clone, Breeze TTS 2 clone;
- **Optional**: Qwen3-TTS Base (labeled “Reference transcript (optional)” in the app). An accurate transcript gives better results;
- **Not needed**: IndexTTS, VoxCPM2 voice clone.

## Cloning by model

| Model | What it needs | Notes |
| --- | --- | --- |
| IndexTTS 2.0 / 2.5 | Reference audio | Finest emotion control; see [[Speech Generation|Speech-Generation]] |
| VoxCPM2 · Voice clone | Reference audio | Clones the voice; style guidance can be added |
| VoxCPM2 · Fine clone | Reference audio + transcript | Keeps the reference's delivery and more detail; no style guidance |
| Qwen3-TTS Base | Reference audio, transcript optional | An accurate transcript gives better results |
| OmniVoice | Reference audio + transcript | The transcript must match the audio |
| Breeze TTS 2 | Reference audio + full transcript | A description can further adjust pace and emotion; a GPU is recommended |

## Voice design

Without a recording, you can describe the voice you want in words:

| Model | How to describe | If left blank |
| --- | --- | --- |
| VoxCPM2, Breeze TTS 2 | Free-form description, e.g. “a warm female voice, steady pace, clear articulation” | Natural delivery |
| Qwen3-TTS VoiceDesign | Free-form description | Required |
| OmniVoice | Pick attributes by category: Gender, Age, Pitch, Delivery (whisper), Accent, Dialect; one per category | Every category can be set to “Auto” |

OmniVoice does not support free-form descriptions.

## Keep a voice consistent

Voice design **has no reference audio**, so each generation picks a voice afresh from the description. Change the text and the voice may change too ([#63](https://github.com/leemysw/yovoice/issues/63)). A fixed random seed brings results closer, but different text can still sound different.

For a stable voice, we recommend:

1. Run voice design on one or two short sentences and regenerate until you hear a voice you like. Saving as reference audio requires a length of 1–60 seconds, so short sentences are enough.
2. In the generation history, use “Save as reference audio” on that clip. The “Reference transcript” is filled in with that generation's text automatically; check it, especially pronunciation marks and special tags.
3. Then switch to **clone** mode, pick this voice and generate your new text. Models that need a transcript fill in the one you just saved.
4. Save these settings as a [[character|Characters-and-Sound-Library]] to reuse them in other projects with one click.

## Notes

- Only clone voices you have the right to use.
- Some model weights are for non-commercial use only: OmniVoice, YuE2, Breeze TTS 2. Check the model licenses before any commercial use; see [Model selection · Licenses](https://github.com/leemysw/yovoice/blob/main/docs/models.md#licenses).
