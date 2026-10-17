# Track order and filenames

Drag tracks into the sequence you want, then keep that sequence where you need it: in filenames, in a playlist file, or in both. The choice applies to the current library.

## Choose how to save the order

| Setup choice | Result |
| --- | --- |
| **Filename Prefixes** | Adds or updates numbers at the start of audio filenames. Sort by Name in File Explorer to see the sequence. |
| **Playlist File (.m3u8)** | Saves the sequence in a playlist file without renumbering the audio filenames. Open the playlist in a compatible player. |
| **Filename Prefixes + Playlist File** | Keeps both numbered filenames and the selected playlist in the chosen order. |

For a new setup, choose a method, select the playlist file when applicable, and review **What TrackIndex will do**. Select **Set up playlist** to apply it.

To change an existing library's method, right-click its sidebar entry and select **Change ordering method**. Review the changes, then select **Apply method**. The same action is available in the **Playlist actions** menu above the track list.

## When filenames and a playlist disagree

An existing playlist can list the tracks in a different order from their filenames. TrackIndex asks which sequence should be the starting point before applying the selected method.

Choose **Use filename order** or the button named **Use [playlist filename] order**, according to the sequence you want to keep. This starting-order decision is separate from how you want to save future changes.

## Show the order in File Explorer

With numbered filenames enabled, a three-track library might look like this:

| Before | After arranging |
| --- | --- |
| `Evening.flac` | `001 - Evening.flac` |
| `Morning.flac` | `002 - Morning.flac` |
| `Night.flac` | `003 - Night.flac` |

In File Explorer, sort by **Name**, ascending, to see that sequence. Sorting by title, artist, date or another property can produce a different order.

These are real filename changes. TrackIndex does not change the song title stored inside the file, so a player that sorts by embedded titles may still display another sequence.

## Use the order in another music player

TrackIndex supports M3U and M3U8 playlist input; its setup offers an M3U8 output. A playlist is a list of file references, so the other player must support the playlist format and be able to access those audio files. Open the playlist itself to use its saved order.

TrackIndex manages the selected playlist rather than every playlist in the folder. When filenames change, references in an existing selected playlist may also need updating, including in filename-based ordering. Other playlists or external shortcuts to the old filenames are not automatically repaired.

Missing, duplicate or unsupported playlist references can prevent a rewrite. Read the reported issue before changing the files; a library does not pull audio from arbitrary external folders just because a playlist refers to it.

## Remove existing number prefixes

Switching to **Playlist File (.m3u8)** stops renumbering tracks; it does not automatically strip numbers already in their filenames.

When playlist-file mode is active and recognized prefixes remain, open **Playlist actions > Remove filename prefixes**. Review and confirm the operation. It removes recognized numeric prefixes while preserving the M3U8 order. Filename conflicts can block the change.

You can undo successful ordering and filename changes while TrackIndex is open. See [Undo, removal and recovery](Undo-Removal-and-Recovery).
