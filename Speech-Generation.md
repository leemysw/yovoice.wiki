A “Speech generation” project turns text into speech. The controls in the right-hand panel change with the model, so the sections below cover the common models one by one.

## Basic workflow

1. Choose “New project” › “Speech generation” and write your text in the script area (1–12000 characters).
2. In the right-hand panel, pick a **model**, then a **voice**: reference audio, a built-in voice or a voice description, depending on the model.
3. Adjust emotion, speaking rate or language as the model allows (see below).
4. Click “Generate speech”. Each generation is saved as a version. In “Generation history” you can play, export or delete it, or use “New project from version” to carry its settings into a new project.

> After you change the text or settings, generate again. Earlier versions stay in “Generation history”.

## Which model to use

| What you have / what you want | Recommended model |
| --- | --- |
| Just a quick read-aloud, any voice will do | Kokoro-82M (built-in voices) |
| A recording you want to clone | IndexTTS 2.0 / 2.5, VoxCPM2, Qwen3-TTS Base, OmniVoice, Breeze TTS 2 |
| No recording; you want to describe a voice in words | VoxCPM2, Qwen3-TTS VoiceDesign, OmniVoice, Breeze TTS 2 |
| A fixed built-in narrator voice with style control | Qwen3-TTS CustomVoice (9 built-in voices) |
| Fine-grained emotion control | IndexTTS |

For each model's input requirements, see [Model selection](https://github.com/leemysw/yovoice/blob/main/docs/models.md).

## IndexTTS: four expression modes

IndexTTS takes the **voice** from a reference audio clip, and the **emotion** from one of the following modes (in the order shown in the app):

| Expression | Description |
| --- | --- |
| Follow voice | Keeps the tone of the reference audio itself |
| Reference performance | Provide a second clip and imitate its emotion and delivery (the voice still comes from the reference audio) |
| Emotion mix | Pick an emotion preset (12 in total under “More emotions”). If needed, expand “Fine-tune emotions” and adjust eight sliders: Happy, Angry, Sad, Afraid, Disgusted, Down, Surprised and Calm |
| Text guidance | Describe the emotion in a sentence, e.g. “gentle and calm, like talking to someone you know well”. You can also turn on “Detect emotion from script”, in which case the description is not used |

- “Emotion strength” (0–100%) controls how pronounced the emotion is. It is hidden in “Follow voice” mode.
- “Speaking rate” controls speed.
- “Language”: IndexTTS 2.0 offers Chinese and English; 2.5 also supports Japanese, Spanish and Arabic.

### Adjust pronunciation

Available only in speech generation projects that use IndexTTS. Select a character or word in the script, click “Adjust pronunciation” in the popover, enter the reading and apply it:

- IndexTTS 2.0: the selected text is replaced with pinyin directly, e.g. 行 becomes `HANG2`;
- IndexTTS 2.5: it is written as an annotation like `<行|HANG2>`. The reading can be pinyin, English phonemes or Japanese kana.

Both approaches rewrite the script, and you can edit or remove them in the script afterwards.

## Controls for other models

- **VoxCPM2**: choose under “Generation mode”:
  - Voice design (default): describe the voice in words; no reference audio needed;
  - Voice clone: clone the voice from reference audio, optionally with style guidance;
  - Fine clone: reference audio plus its transcript; keeps the reference's delivery and does not apply style guidance.

  See [[Voice Cloning and Design|Voice-Cloning-and-Design]].
- **OmniVoice**: switch between voice design and voice clone. Voice design picks attributes by category, one per category. “Language” is detected automatically when left blank. There are also “Speaking rate” and “Non-verbal sounds” (insert laughter, sighs and so on into the script).
- **Qwen3-TTS CustomVoice**: choose one of the 9 built-in voices under “Built-in voice”, and optionally write a style request in “Voice description”, e.g. “soft and gentle, at a relaxed pace”. On all Qwen3-TTS models, “Language” is detected automatically by default, or you can pick one of 10 languages.
- **Breeze TTS 2**: switch between voice design and voice clone. Write the description in the same language as the script. Chinese scripts can include `[笑]` and `[叹气]`; English scripts use `(laugh)` and `(sigh)`.
- **Kokoro**: pick a language first, then one of that language's built-in voices. 1.0 Official supports several languages (not Japanese); 1.1-zh has 100 Chinese voices (experimental). Cloning and emotion control are not supported.

## Advanced settings

The options under “Advanced settings” vary by model; the defaults are fine in most cases. Common ones:

- **Random seed**: with a fixed seed, the same text and settings produce closer results, which makes comparison easier.
- **Text chunk size**: long text is split into chunks of this many characters and generated in order (0 uses the model default). With chunks that are too long, VoxCPM2 tends to clip or drift lower in pitch, and Breeze TTS 2 tends to drag. See [[FAQ]].
- **Long-form strategy** (VoxCPM2 only): “Continuation” uses the previous chunk as the prompt for the next, for smoother transitions; “Independent” aligns every chunk directly to the reference audio.
- Other examples: temperature, Top P / Top K, repetition penalty (IndexTTS, Qwen3-TTS and others); guidance strength and inference steps (VoxCPM2, OmniVoice); pause between segments and randomize emotion (IndexTTS).

## Tips

- Generate the same text a few times and keep the most natural take. This is how yovoice is meant to be used.
- Save voice settings you use often as a “character” and apply them in one click next time. See [[Characters and Sound Library|Characters-and-Sound-Library]].
- To combine several characters and multiple clips, use “Story narration”. See [[Story Narration and Timeline|Story-Narration-and-Timeline]].
