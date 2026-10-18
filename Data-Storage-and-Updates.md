## Where your data lives

All yovoice data stays in the **data directory** on your computer and is never uploaded:

| System | Default location |
| --- | --- |
| macOS | `~/.yovoice` |
| Windows | `C:\Users\<username>\.yovoice` |
| Windows · first installed on another drive (such as D:) and the system drive has no `.yovoice` yet | The `yovoice-data` folder next to the install directory, so it doesn't fill up the system drive |

See the actual location and a breakdown of disk usage in Settings › General › Storage. The main contents are:

| Folder / file | Contents |
| --- | --- |
| `models/` | Downloaded models, usually the largest |
| `outputs/` | Generated audio |
| `voices/` | Reference audio |
| `downloads/` | Download cache (supports resuming) |
| `runtime/` | Inference engine |
| `logs/` | Logs |
| `yovoice.db`, `yovoice.backup.db` | Records of projects, voices, settings and more (SQLite); the backup refreshes at startup and every 30 minutes after that |

> Don't manually delete or rename files in `outputs/` or `voices/`. Delete projects, versions and voices inside the app, and yovoice will clean up the matching files.

## Moving to another drive

**The whole data directory**: in Settings › General › Storage, click “Change location” and choose an **empty folder**:

1. yovoice copies all data to the new location. Don't close the app or disconnect the drive while it runs;
2. When it's done, the app restarts automatically and uses the new location;
3. The old directory is deleted automatically after the restart to free up space.

The new location can't be inside the app's install directory or inside the current data directory.

**Models only**: models take up the most space and can be stored on a larger drive on their own. In Settings › Models › Model save location, click “Change location”.

If the data directory is on an external drive that isn't connected, yovoice warns you at startup. Connect the drive and click “Retry”; if you're sure you no longer need the original data, choose “Create Empty Folder” in the dialog to start with empty data.

## Assets page (coming in the next release)

The “Assets” page in the sidebar lists every generated file in one place:

| Type | What it holds |
| --- | --- |
| Generated audio | Versions from speech, music and score generation |
| Narration clips | Line-by-line clips generated in story narration |
| Reference audio | Reference recordings in the sound library |
| Timeline media | Audio uploaded to a timeline |
| Images | Images generated through ChatGPT (Codex) |

- The top shows the total count and space used, and “Storage settings” at the top right jumps to the storage settings. “By type” shows how much each type uses; click one to show only that type.
- Filter by type, project or usage (In use / Not in use), search by name, project or character, and click a column header to sort.
- Play audio and preview images directly; the project name jumps back to that project.
- Select several items and choose “Delete selected”. The space to be freed is shown first, and deletion can't be undone.
- Reference audio still used by a character or project is not deleted; choose “See why” to see what was skipped. Remove timeline media from the timeline of its project.
- Items whose file is no longer on disk are marked “File missing”.

## Freeing up space

- **Models**: use “Remove model” in Settings › Models. Models downloaded by the app are deleted along with their files; models detected from a folder you specified are only unregistered, and their files are kept.
- **Versions and reference audio**: delete them on the history page or in the sound library; the sound library supports bulk deletion. From the next release you can also filter and bulk-delete them on the “Assets” page — starting with “Not in use” items is the quickest way.
- **Clean residuals**: “Clean residuals” in Settings › General › Storage reclaims orphaned files and leftover versions that haven't been referenced for more than 24 hours.

When the disk is full, content can't be saved and yovoice will tell you. Free up space or move the data directory, then try again.

## Backups

- **A single project**: choose “Export project” from the “…” menu on the story narration timeline to get a `.yovoice` file that includes the audio, voices and characters it uses. On another computer, open it with “New project › Import project”.
- **All data**: quit yovoice, then copy the entire data directory.

## Logs

When something goes wrong, logs help pin down the cause: in Settings › General › Diagnostics, click “Open log folder”.

**Logs page** (coming in the next release): Settings › Logs shows the logs right in the app. Filter by level, module, time range and keyword, and open an entry for full details. When reporting a problem, click “Export diagnostics” and attach the file to your issue. Logs record only actions, IDs, timings and errors — never your text, lyrics or keys — and your home folder appears as `~`.

| Log file | What it records |
| --- | --- |
| `host.log` | Window app: startup, exit, saving (Windows only) |
| `host-service.log`, `service.log` | Local service, including AI requests |
| `engine.log` | Inference engine |
| `update-check.log` | Why an update check failed |
| `update-install.log` | Update installation |

Logs may contain file paths. Before pasting them into an issue, check for anything you don't want to make public.

## Updates

See [Installation · Updates](Installation#updates).
