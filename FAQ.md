Grouped by topic. If you can't find an answer, please [open an issue](https://github.com/leemysw/yovoice/issues) with your OS version, installer, model, steps to reproduce and logs (see [Data, Storage and Updates · Logs](Data-Storage-and-Updates#logs)).

## Installation and startup

**Are Intel Macs supported?**
Not yet — only Apple Silicon builds are available ([#1](https://github.com/leemysw/yovoice/issues/1)). Intel Macs could only run inference on the CPU, which would be very slow.

**Windows says “yovoice is already running”, but I can't see the window?**
When you close the window, yovoice stays in the system tray. Click the yovoice icon in the tray at the bottom right to open the window.

**Which Windows installer should I use?**
Without an NVIDIA GPU, use `-setup.exe`. With an NVIDIA GPU, prefer `-cuda12.4-setup.exe`; with a recent driver you can use the smaller `-cuda13.3-setup.exe`. If you picked the wrong one, you can switch in Settings › Inference engine. See [[Installation]].

**I get “Engine failed to start” or “Engine start timed out”?**
1. In Settings › Inference engine, make sure the runtime for the selected compute device is installed; “Reinstall” it if needed;
2. Try a different compute device — for example, if the GPU fails, use the CPU first to confirm the workflow runs;
3. Check `engine.log` in the log folder.

**It says the runtime needs an update?**
The music models (ACE-Step 1.5, YuE2) and Breeze TTS 2 need audio.cpp v0.9.1 or later. Click “Update” in Settings › Inference engine.

**On quit, it says “Could Not Save Your Work”?**
Choose “Back Up and Quit” to save the current project to a file, then attach the log folder to an issue.

**How do I change the interface language?**
Settings › General › Interface language. The change applies immediately, no restart needed. Since v0.3.0, 12 interface languages are supported and the first launch picks one based on your system language; v0.2.1 and earlier only have Simplified Chinese and English.

## Downloads

**Model downloads are slow or failing?**
- Under “Download source” in Settings › Voice models (or Music models), switch between ModelScope, Hugging Face and HF Mirror and pick whichever is fastest on your network;
- If needed, set a proxy in Settings › General › Network proxy (HTTP, HTTPS and SOCKS5 are supported);
- Downloads can resume: after a failure, click “Resume download” instead of starting over.

**The inference runtime downloads slowly?**
The runtime downloads from GitHub, so the model download source has no effect on it. You can configure a proxy in Settings › General › Network proxy. On Windows with an NVIDIA GPU, you can install `-cuda12.4-setup.exe` or `-cuda13.3-setup.exe` directly; they bundle the CUDA runtime, so there's nothing extra to download.

**It says “Checksum failed”?**
The downloaded file doesn't match the published checksum, usually because of the network or the download source. Switch download source and retry.

**Can I import models I converted myself (e.g. GGUF)?**
No. Only the model packages listed in the app or CLI can be downloaded and used.

## Generation

**Generation fails?**
The most common cause is running out of VRAM or RAM. You can:
- Use a lower precision (e.g. Q8 instead of BF16), or a smaller model. Settings › Voice models and Settings › Music models list one row per model; switch the precision there to download that version;
- Close other programs that use the GPU;
- On Apple Silicon machines with 8 GB of memory, start with small models such as Kokoro or Qwen3-TTS 0.6B;
- If it still fails, check `engine.log` and attach it to an issue.

**In long texts, the voice “blows up” toward the end, or the pitch keeps dropping?**
This comes from chunks that are too long: when a single chunk is too long for an autoregressive model, the voice drifts or even distorts, and it gets more off-key the further it goes ([#62](https://github.com/leemysw/yovoice/issues/62)).
- VoxCPM2 uses 200 characters per chunk by default, up to 400. If it still distorts or drifts, set “Text chunk size” to 150–200 in “Advanced settings”;
- When cloning, if you want every chunk to match the reference audio directly, set “Long-form strategy” to “Independent”.

**Breeze TTS 2 drags, repeats, or leaves long silences at the end of sentences?**
First shorten chunks to 80–120 characters, then lower the temperature to 0.6–0.8. CPU inference drags more easily, so a GPU is recommended. See [Choosing a model · Breeze TTS 2](https://github.com/leemysw/yovoice/blob/main/docs/models.md#breeze-tts-2-and-dragging-speech).

**With voice design, the voice changes when I change the text?**
Voice design picks a new voice from the description every time ([#63](https://github.com/leemysw/yovoice/issues/63)). Design a voice you like with a short sentence first, save it as reference audio, then generate in clone mode. Steps: [Voice Cloning and Design · Keep a voice consistent](Voice-Cloning-and-Design#keep-a-voice-consistent).

**Why can't YuE2 generate instrumentals or let me choose a duration?**
YuE2 only generates songs with vocals, sung section by section from the lyrics, so the length is set by the lyrics. For instrumentals, use ACE-Step 1.5.

## Voices and files

**I can't delete a reference audio — it says it's in use?**
It's still used by the current settings of a character or project. Replace or remove the reference in that character or project first, then delete it. Past generated versions don't count as references. The sound library supports bulk delete; items still in use are skipped with a notice.

**What are generated audio files named? Can I customize the name?**
Since v0.2.1, new files are named like `20261016-091530_text-excerpt_3822129d.wav` (generation time, the start of the text, an ID); the name can't be customized. To name a file yourself, use “Export audio” in “Generation history” to save a copy. Don't delete audio from the data directory by hand — deleting inside the app also cleans up the records.

**Importing subtitles or text says it can't be decoded?**
UTF-8, UTF-16 with BOM, and GBK/GB18030 are supported. If it still fails, re-save the file as UTF-8 in Notepad or a text editor and import again.

**On macOS, recording says it can't access the microphone?**
Quit and reopen yovoice. If that doesn't help, allow yovoice in System Settings › Privacy & Security › Microphone.

## Local API and command line

**I can't find “Local API” in Settings?**
The Local API is available from v0.2.1. Please update to the latest version first.

**The Local API shows “Not started”?**
Usually the port is taken by another program. Choose a different “Port” (1024–65535), e.g. 18080.

**The CLI says the data directory is in use?**
The CLI (including `yovoice mcp` and `yovoice serve`) and the desktop app use the same data directory by default, and only one of them can use it at a time. Quit the desktop app, or use the “Local API” instead. You can also pass `--data-dir` to the CLI to use a separate directory, but a new directory needs `yovoice setup` again and its own model downloads.
