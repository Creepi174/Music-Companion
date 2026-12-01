# music_companion design doc

# design
- maybe änlich wie nextcloud als tray only app und das main fenster ist der "editor"

## UI / widgets
- playback controlls
	- *overide toggle*
	- *reordable left / reordable right*
- tabs
	- "library"-tab
		- *overide toggle*
		- "library list"-subtab
			- *overide toggle*
		- "playback list"-subtaab
			- *overide toggle*
	- "settings"
		- *in eigenem fenster damit man besser das main UI live testen kann beim ändern der einstellungen*
		- setting-tabs
			- *plugins können eigene hinzufügen*
	- "von plugins"
		- *leiste kan an jede "editor"-fesnter-seite attached werden*
		- *reordable*
	- sub tabs
			- *merken sich welcher sub tab, des tabs, zuletzt ausgewählt war*
			- *sind eine 2. spalte die mit tabs wandert*
			- *reordable*
- werkzeuge
	- *overide toggle*
	- *reordable*
	- *leiste kan an jede "editor"-fesnter-seite attached werden*
	- *immer zwischen fenster rand und tabs*

## backend
- general-overide-toggels
	- close main window to tray / close main window to exit
- events
	- next song
	- playback list size change
- functions
	- scan folder -> all, for app, valid files

## listen
- einzel element
	- kan belibige daten enthalten
		- anzeige komponents und "search include"-flag
	- hinter jeder costom information ist hinterlegt welche funktionen aus dem origin plugin zur verarbeitung zum tragen kommen sollen
	- element typen
		- *"vanilla-song"(nicht änderbar). aber plugins können eigene typen hinzufügen*
		- jeder typ hat eine intaractions definition und kan widget-listen beinhalten
- elemente-liste im UI
	- list element types: *normal*, *seperator*, *sub list*(folable)
	- extra options zur verwaltung der liste kan das plugin mit togglevalues automatisch anzeigen lassen
		- search
		- filter/order
			- sorting seperator (zb anfangsbuchstaben bei alpahbet sorting)
		- collaps all / un-collaps all

## reorder able widgets
a list of elements that show information or do actions.
every editable list can *reorder*, *space*, *seperator*, *hide*, *folder* and be fully customzed in the app settings. multiple layouts can be saved
- widget typen
	- toggle
	- dropdown auswahl
	- button
	- slider
	- text
		- *makierbar / nicht makierbar*

## playlist building in playlist plugin
- eine playlist auswählen, diese ist wie like oder favorite sofort accesable. durch random songs skipen und damit in die playlist adden oder removen. optional, versucht mit bisherigem playlist inhalt ein wenig im randomizer zu guessen was passen könnte, bzw playlist-additions recomet wie in spotify


# base
- plugin van make custom c++ music processor
- plugin save files
- per song data storage
- dynamic plugin enable/disable. speichere welche plugins aktiviert waren. Pligins in projektexternen folder, reloadable ohne App neustart
- ui additable by plugins. maybe base ui als plugin idk
- plugin dependency system
- search engine. Plugins können Informations typen adden
- plugins können eigene API implementieren
- base Funktions sind im ui zugänglich bis ein plugin die overite flag dieser Funktion setzt (musik folder, library)
- console (at launcher like)
- playlist like titel liste wie in samsung musik. Toggle ob fertig abgespielte entfernt werden

# plugins
- crossplatform+multiplayer synced listen and library
- Plex/radio streaming
- wrap deezer/spotify/ytMusic
- songlist files (compat song_file_duplicates)
- warteschlange
- song file duplicates (use spectogramm)
- playback lautstärke aller songs angleichen
- equlizer
- spectogram
- bpm calculator
- DJ (use bpm, use most-played-songs)
- playback speed + pitch
- playback crossfade
- remove/skip silence at beginning and and of songs. define custom regions that dont play
- pause playback if defined-other-media is playing
- editable song metadata
- spotify downloader (use yt downloader)
- youtube downloader 
- song metadata finder (zb auf deezer nach daten zu song suchen)
- popular/most-played songs/artists
- live audio visulizer
- random play
- repeat play
- favorites
- likes
- mood tags
- Popper library (use file-duplicates. artist, album, duplicates grooping; excluding loaded loaded files)
- Musik fordert finder (use musik-folders. scannt full mashine for Musik folders)
- per song/playlist EQ (use equlizer)
- Auto backround
- zuletzt gehöhrte songs liste
- TTS radio ansagen zwischen songs
- uhrzeit vorhersage wan playlist fertig gehört ist
