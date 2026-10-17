The “Sound library” keeps your voice assets in one place. It has two parts:

| Category | What it is |
| --- | --- |
| Reference audio | Recordings you imported, recorded or saved from generated results, used to clone voices |
| Characters | A saved set of **voice settings**: model, voice, emotion, speaking rate, advanced settings and so on, plus a demo clip |

## Why use characters

When the same voice is reused across projects and speakers, re-tuning the settings each time is tedious and easily inconsistent. Once you save tuned settings as a character:

- Select it under “Choose character” in the right-hand panel of speech generation to apply the settings; your script stays unchanged;
- Click “Use character” on a character card in the sound library to choose which project to apply it to (or “New text narration”) and which speaker in a story narration;
- In story narration's “Speaker settings”, assign the character to a speaker.

Editing a character does **not** update projects that already use it. If you want the changes, select the character again in that project.

## Create a character

1. There are three entry points: in the “Choose character” dropdown of speech generation, choose “Save as character” (saves the current settings) or “New character”; or click “Create character” on the “Characters” tab of the sound library.
2. Enter a character name, up to 120 characters.
3. Write a preview line (up to 2000 characters) and click “Generate demo”. The preview script is only for the demo and does not replace the project's script. If the model isn't installed yet, you can save the settings first and generate the demo once it's installed.
4. Click “Save character” or “Save and apply”. Use “Save character as” to duplicate an existing character.

After the settings change, the demo is marked “Demo out of date”, and you can click “Regenerate demo”.

## Multiple performances

Besides the “Default” performance, a character can have more: click “Add performance” on the character edit page, for example “Calm”, “Excited” and “Whisper” versions of the same voice:

- Each performance is an independent set of settings. A new one copies the current settings, and you can then edit it separately;
- Up to 32 performances; they can be renamed or deleted, and names must be unique;
- After applying a character in speech generation, switch between them under “Performance”;
- In story narration, each line can use its own performance; lines without one use the default performance.

## Deleting and references

- **Deleting a character**: projects that use it are unlinked but keep the settings they had, so they are unaffected.
- **Deleting reference audio**: if it is in use by a character (including any of its performances and demos) or by a project's current settings, it can't be deleted directly; replace it or remove the reference first. Generated history versions don't count as references. It also can't be deleted while a generation is running.
- If a character's reference voice is missing, you'll see a notice; click “Remove voice references” and choose again.
- The sound library supports “Bulk delete” for reference audio; clips that are still referenced are skipped, with a notice.
