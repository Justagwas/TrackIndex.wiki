# Undo, removal and recovery

TrackIndex saves library changes as you work and keeps undo history while the application is open. That history covers changes such as reordering, filename changes, imports, track removal and playlist updates; it is not a permanent backup of your music.

## Undo or redo a change

1. Select the affected library.
2. Press **Ctrl+Z** to undo its latest available change.
3. Press **Ctrl+Shift+Z** or **Ctrl+Y** to redo an undone change.

You can also use **Undo** and **Redo** in the **Playlist actions** menu. A notification after an operation can offer the corresponding action.

Undo history is kept per library while TrackIndex is open. Appearance settings and removing a library from the sidebar are not track-edit operations in that history. Changes made by another application can prevent an undo from being applied safely.

## Remove tracks from a library

Select the tracks, then press **Delete** or use the selected-track removal action in the context menu or **Playlist actions** menu. TrackIndex asks for confirmation unless you have disabled **Confirm before removing tracks** in Settings.

This removes the audio files from that library folder, not just entries from a playlist file. TrackIndex keeps the removed audio in local recovery storage while it is open, so undo can restore it.

On normal close, TrackIndex sends retained removed files to the Windows Recycle Bin. If cleanup cannot finish, it retains recovery data for later handling. Do not treat that data as disposable cache.

If the tracks were imported by copying from another folder, those original source files remain where they were. Removing a track does not delete a separate original outside the library.

## Remove a sidebar entry without deleting music

Right-click the library and choose **Remove from TrackIndex**. This forgets the library entry without deleting its folder, audio or playlist files.

This is not a delete-library command. To show the library again, use **Open Folder** or **Scan for libraries**. It is also not a way to undo track changes already made inside the folder.

## After an interrupted session

If TrackIndex closes before finishing session cleanup, the next start checks for interrupted work. When the previous session can be handled safely, **Previous session found** offers:

| Choice | Meaning |
| --- | --- |
| **Keep Changes** | Keep the completed library edits and finish accepting the session. |
| **Restore Session Start** | Attempt to return the affected libraries to their state at the beginning of that session. |

Read any recovery messages before continuing. If TrackIndex cannot safely determine what happened, it leaves the recovery data untouched and reports that attention is needed. Recovery is not guaranteed when files have been externally changed, lost or damaged.

## Recovery storage

Library recovery data is kept in a `.trackindex-recovery` folder inside the affected library, with session records in TrackIndex's local application data. Keep both intact while recovery is pending. Deleting either can remove information or audio needed for restoration.

If a recovery operation remains blocked, retain the reported message and describe the actions that preceded it when [reporting an issue](https://github.com/Justagwas/TrackIndex/issues). Avoid including personal music files or private folder details unnecessarily.
