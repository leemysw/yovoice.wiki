Download the installer for your platform from [Releases](https://github.com/leemysw/yovoice/releases) or the [website](https://yovoice.leemysw.com).

## Which installer to choose

| Your computer | Installer | Notes |
| --- | --- | --- |
| Mac · Apple Silicon (M1 or later) · macOS 14+ | `.dmg` | Open it and drag yovoice into “Applications”. Includes the Metal runtime for GPU inference |
| Windows 10/11 · no NVIDIA GPU | `-setup.exe` | Includes the CPU runtime; you can also switch to Vulkan (experimental) in Settings |
| Windows 10/11 · NVIDIA GPU, older driver | `-cuda12.4-setup.exe` | Includes the CUDA 12.4 runtime, compatible with older GPUs and drivers |
| Windows 10/11 · NVIDIA GPU, newer driver | `-cuda13.3-setup.exe` | Includes the CUDA 13.3 runtime; smaller installer |

> Picked the wrong one? No problem: with any Windows installer you can change the compute device in Settings › Inference engine and install the CUDA or Vulkan runtime as needed. If you're unsure and have an NVIDIA GPU, start with `cuda12.4` — it works on more systems.

**Not yet supported**: Intel Macs ([#1](https://github.com/leemysw/yovoice/issues/1)) and a Linux desktop app. On Linux you can use the [CLI](https://github.com/leemysw/yovoice/blob/main/docs/cli.md).

If the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) is missing, the Windows installer downloads and installs it.

## Hardware recommendations

Models are downloaded separately and range from a few hundred MB to over 10 GB. Estimate based on what you want to do:

| What you want to do | Recommended setup | Recommended models |
| --- | --- | --- |
| Quick reading, narration | Any CPU, 4 GB+ RAM | Kokoro-82M (Q8, about 190 MB) |
| Voice cloning, voice design | 4–6 GB VRAM, or Apple Silicon with 8 GB+ memory | VoxCPM2, IndexTTS 2.0 / 2.5, Qwen3-TTS |
| Full song generation | 12 GB+ VRAM, or Apple Silicon with 16 GB+ memory | ACE-Step 1.5, YuE2 |

See [Model selection](https://github.com/leemysw/yovoice/blob/main/docs/models.md) for each model's size, precision and capabilities. Leave enough disk space: models, generated audio and the download cache all live in the data directory (see [[Data, Storage and Updates|Data-Storage-and-Updates]]).

## First launch

- **macOS**: release builds are signed and notarized by Apple, so you can open them directly.
- **Windows**: open yovoice from the Start menu.
- Once it's open, download a model from the setup card at the top of the create page. See [[Getting Started|Getting-Started]].

**Closing the window doesn't quit the app**:

- On macOS, yovoice keeps running after you close the window; click the Dock icon to reopen it. Press ⌘Q to quit completely.
- On Windows, yovoice stays in the system tray after you close the window; click the tray icon to reopen it, or choose “Quit” from the tray menu. If you see “yovoice is already running”, look for it in the tray as well.

## Updates

- yovoice checks for updates at startup and every 4 hours after that. New versions download in the background; when the download finishes you can choose “Restart to update”. Your current project is saved before restarting.
- To check manually, click “Check for Updates…” in the app menu on macOS or in the window's “Help” menu on Windows. You can also go to Settings › General › Version and updates.
- On Windows, automatic updates only update the app itself and keep your installed inference runtime. If a new version recommends a newer runtime, upgrade it in Settings › Inference engine.

## Uninstalling

Uninstalling the app does not delete your projects or models. Data is stored in `~/.yovoice` by default; if you first installed on a non-system drive on Windows, it's in the `yovoice-data` folder next to the install directory. You can see the actual location in Settings › General › Storage, and delete it manually once you're sure you no longer need it. See [[Data, Storage and Updates|Data-Storage-and-Updates]].
