# Libraries and playlists

A TrackIndex library is a folder containing audio files. The sidebar remembers your libraries so you can move between them without opening each folder again.

Each library uses the audio files directly inside its folder. Tracks in subfolders are not combined into the parent library; those folders can be opened as separate libraries.

## Open existing music

1. Select **Open Folder** and choose the folder containing your tracks.
2. If setup appears, choose [how to save the track order](Track-Order-and-Filenames).
3. Review the proposed changes before selecting **Set up playlist**.

Opening an existing folder works with the files already there. It does not copy the whole library into a separate TrackIndex collection. If you enable numbered filenames, TrackIndex changes the filenames in that folder.

## Create a playlist

1. Check the destination under **Settings > Music libraries**. Use **Change music folder** if you want a different location.
2. Select **Create Playlist** and enter a name that is not already used in that destination.
3. TrackIndex creates a new folder and an empty `.m3u8` playlist inside it.
4. Add music by dropping audio files into the track list, then arrange the tracks.

A playlist file stores references to audio files and their order. It does not contain the audio itself. Keep the library's audio files with the playlist when you move or copy it elsewhere.

## Find libraries beneath your Music folder

Use **Settings > Music libraries > Scan for libraries** to look for folders containing supported audio beneath your configured Music folder. Choose the folders to remember from the results. Scanning and selecting libraries do not rename or move their music files.

This discovery can find several levels of folders, but each result remains a separate library. You can also use **Open Folder** for music outside the configured Music folder.

## Add and arrange tracks

Drop audio files from File Explorer into the track list. Imports copy files into the current library, leaving the original source files intact. Choose the insertion position in the list, then wait for the import to finish.

To reorder tracks, drag a row to its new position. Use **Ctrl+click** to select separate rows or **Shift+click** to select a range, then drag the selection together. Press **Escape** during a drag to cancel that drag.

TrackIndex saves successful changes using the library's chosen ordering method. A failed or blocked operation displays a message; resolve the reported problem rather than assuming the visible arrangement was saved.

## Supported audio formats

MP3, WAV, FLAC, OGG, OPUS, M4A, AAC, WMA, AIFF and AIF.

Track details and artwork depend on the information available in each file. TrackIndex reads that information for display; arranging a library does not edit embedded tags or convert the audio.

## Manage the sidebar

Right-click a library for **Rescan**, **Open in Explorer**, **Change ordering method** or **Remove from TrackIndex**.

**Remove from TrackIndex** forgets the sidebar entry. It does not delete the folder or its music. To add it again, use **Open Folder** or scan for libraries. Removing individual tracks has different consequences; see [Undo, removal and recovery](Undo-Removal-and-Recovery).
