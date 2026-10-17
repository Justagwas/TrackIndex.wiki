# Settings and troubleshooting

Open **Show settings** from the footer to change interface preferences, manage library discovery or check for updates. Ordering choices belong to each library and are changed through **Change ordering method**.

## Settings reference

| Setting or action | Purpose |
| --- | --- |
| **UI size** | Scales the interface from 75% to 200%. |
| **Confirm before removing tracks** | Controls the confirmation shown before removing audio from a library. |
| **Change music folder** | Chooses the root used for library discovery and new playlists. It does not move existing music. |
| **Scan for libraries** | Finds music folders beneath the configured root and lets you choose which to remember. |
| **Automatic updates** | Enables automatic update checks. |
| **Check for updates now** | Requests an update check. |
| **Reset all settings** | Restores interface, update, removal-confirmation and playback preferences; remembered libraries are preserved. |

The footer also provides light/dark appearance and an option to keep the window on top.

## Installer, standalone and local data

Choose the installer for a normal setup, or standalone to run without installing. Both packaged versions include the playback runtime; you do not need to install them separately.

Both versions store settings and session records under:

```text
%LOCALAPPDATA%\TrackIndex
```

Standalone does not mean settings travel with the executable. Music remains in the folders you open or create, and library recovery data stays inside the affected music folder. See [Undo, removal and recovery](Undo-Removal-and-Recovery) before clearing recovery data.

Music organization and playback operate locally. Update checks and downloads use the network, and project links open external websites. TrackIndex does not need an online music account to organize or play your local library.

## A folder or track is missing

1. Check that the music drive is connected and the files are available in File Explorer.
2. Confirm that the audio files are directly inside the folder you opened. Open subfolders as separate libraries when needed.
3. Check the [supported audio formats](Libraries-and-Playlists#supported-audio-formats).
4. If files changed outside TrackIndex, right-click the library and select **Rescan**.

For a missing sidebar entry, use **Open Folder** or check the discovery root with **Change music folder**, then **Scan for libraries**. Scanning does not combine all subfolders into one track list.

## The order looks different elsewhere

For File Explorer, enable numbered filenames and sort by **Name**, ascending. A title or artist sort uses different information.

For another music player, open the saved playlist in a player that supports it. Shuffle, sorting rules or missing file references in that player can change what you hear. See [Track order and filenames](Track-Order-and-Filenames) for the available methods and their consequences.

## A file change or undo is blocked

Read the operation's message first. A destination may already exist, a file may be unavailable or in use, the folder may not be writable, or its contents may have changed since TrackIndex last checked them.

Resolve the reported cause, avoid simultaneous edits to the same music folder in other applications, then rescan before retrying. Do not delete recovery files to bypass a warning. For interrupted work, follow [the recovery guidance](Undo-Removal-and-Recovery#after-an-interrupted-session).

## Playback is unavailable or silent

Check TrackIndex's volume and mute controls, the Windows volume mixer and the selected Windows audio output. Confirm that the audio file is still present and try another supported file.

If TrackIndex reports that its playback runtime is unavailable, use a complete official download or reinstall the official package. Library organization can remain available even when playback is not. For a source checkout, see the developer setup guidance in the [README](https://github.com/Justagwas/TrackIndex/blob/main/README.md).

The file's format information opens **Source** and **Output** details, which can help distinguish the file's properties from the active output device. TrackIndex does not currently provide a separate output-device selector.

## Report a problem

Use the [issue tracker](https://github.com/Justagwas/TrackIndex/issues). Include the TrackIndex version shown under **Settings > Updates**, your Windows version, whether you use the installer or standalone build, the exact message and the steps needed to reproduce the issue. Remove personal paths or other private details from screenshots where appropriate.
