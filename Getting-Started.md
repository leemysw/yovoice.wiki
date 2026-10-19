Going from opening yovoice for the first time to generating your first speech takes about: the time to download one model + one minute.

## 1. Get ready to generate

The first time you open yovoice, a sample project, “Morning narration”, is already set up. A card saying “N left before you can generate” appears at the top of the create page, listing what's still missing. You can finish each item right in the card, and the card hides once everything is ready.

- **Download a model**: the sample project uses **IndexTTS 2.5** by default (about 3.5 GB, needs reference audio). For a quicker first try, click “Choose another” and use **Kokoro-82M** instead (about 190 MB, fast even on CPU, no reference audio needed). After it downloads, switch the model to Kokoro in the right panel.
- **Install the engine**: every installer already includes the inference engine ([audio.cpp](https://github.com/0xShug0/audio.cpp)), so this item is usually done from the start. It only appears when a model needs a newer runtime or you changed the compute device in Settings; just click “Install” or “Update”.
- **Choose a voice**: cloning models such as IndexTTS need a reference audio clip. Click “Choose reference audio” to add one; see [[Voice Cloning and Design|Voice-Cloning-and-Design]]. Kokoro uses built-in voices, so you can skip this step.

> If downloads are slow, switch between ModelScope, Hugging Face or HF Mirror under “Download source” in Settings › Voice models (or Music models), or set a proxy in Settings › General › Network proxy.

## 2. Create a project

Click “New project” at the top of the sidebar and choose a type:

| Project type | What it's for |
| --- | --- |
| Speech generation | Turn a piece of text into speech, generate it repeatedly, and pick the best take |
| Story narration | Import subtitles or enter lines one by one, voice multiple characters line by line, and edit on a timeline |
| Music generation | Write a style and lyrics to generate a song or instrumental |
| Score generation | Import MIDI or sheet music and render a soundtrack; under the “Score generation” tab of the sidebar's “Music generation” page |

The same menu also has:

- **Import a file to voice**: TXT and Markdown create a speech project; SRT, VTT and ASS subtitles create a story narration project;
- **Import project**: open a `.yovoice` project file someone shared with you or that you backed up.

## 3. Write content and shape the voice

- Type the text to be read in the editor (up to 12,000 characters).
- Pick a model and voice in the right panel, and adjust emotion, speed or language as needed. Controls vary by model; see [[Speech Generation|Speech-Generation]].

## 4. Generate, listen, export

- Click “Generate speech”. Each generation is saved as a version, so generate a few times, compare, and pick the most natural one.
- Listen in the player, then use “Export audio” to save it as WAV.
- To arrange multiple clips together and add background music, use the “Story narration” timeline; see [[Story Narration and Timeline|Story-Narration-and-Timeline]].

## Next steps

- Use your own voice: [[Voice Cloning and Design|Voice-Cloning-and-Design]]
- Keep a voice consistent across projects: [[Characters and Sound Library|Characters-and-Sound-Library]]
- Generation not going well: [[FAQ]]
