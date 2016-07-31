## [Download](https://github.com/Ski-lleR/Snippets-WebDev/blob/master/Media/picard-renaming-script) the file

**Here is a script for music renaming in MusicBrainz Picard.**

## Features :
- Organize root music folder with last.fm category OR artist initial
- Can use custom sub-folder for each main type [Album/Single/EP...]
- Can use custom sub-folder for compilation [!various]
- Exclude type album from using sub-folder
- Custom folder for soundtrack/various
- Alphabetize artist without leading "The"
- Improve tag displaying on some device
- Filtered character for files & folders naming
- Include media type in folder name [when it's not CD]
- Sub-folder for multi-disc [setting to disable sub-folder]
- Custom folder tag for multi-disc CD/Vinyl [CD1/Disc1 by default]
- Put multi-CD release in same folder [naming become 101/102/201...]
- Vinyl can use musicbrainz style for track [A1/A2/B1...]
- Custom settings

## Changelog :
#### [0.4.2] - 2016-07-31
- [Added]  Setting to use first letter of artist first/last name
- [Changed] Use date instead of original date for folder naming (avoid 2 variant of one album with the same name to end up in the same folder)
- [Changed] No more empty bracket when media type is undefined

#### [0.3.5] - 2016-07-10
- [Changed] Add leading zero to disc tag when disc count>9 (eg. AlbumName/CD01)

#### [0.3.4] - 2016-07-10
- [Fixed] Subtitle position was landing after media type

#### [0.3.3] - 2016-07-10
- [Changed] Better handing of main/secondary type ordering

#### [0.3.2] - 2016-07-10
- [Fixed] Fix typo when getting if it's EP

#### [0.3.1] - 2016-07-10
- [Added] Handle live for main type
- [Fixed] Main type ordering now check for Compilation->Live->Single->EP->Broadcast->Other->Album (i do this because tag type can be "album; live", so with the old method we ended up with path like Album/Lives/AlbumName, now it's Lives/AlbumName)

#### [0.2.0] - 2016-07-10
- [Added] Custom folder tag for multi-disc CD/Vinyl [CD1/Disc1]
- [Added] Put multi-CD release in same folder [naming become 101/102/201...]
- [Added] Vinyl can use musicbrainz style for track [A1/A2/B1...]
- [Changed] Code cleanup in multi-disc naming to prevent duplicate code

#### [0.1.0] - 2016-06-26
- Initial release

## Needed :
- Last.fm.ng plug-in [for category trending]
  -> https://github.com/fdemmer/Picard-Last.fm.ng-Plugin
- Disable option like Unicode to ASCII, remove non ASCII etc...since the script replace certain characters with there Unicode equivalent.

## Path sample [with defaults settings] :

★ 1st level ★  
~/Music/SoundTracks  
~/Music/Various  
~/Music/Category  

★ 2nd level ★  
~/Music/SoundTracks/Album name - 2016 [Vinyl]  
~/Music/Various/Album name - 2016 [Vinyl]  
~/Music/Category/Artist, The  

★ 3rd level ★  
~/Music/SoundTracks/Album name - 2016 [Vinyl]/CD1~subtitle  
~/Music/Various/Album name - 2016 [Vinyl]/CD1~subtitle  
~/Music/Category/Artist, The/Compilations  
~/Music/Category/Artist, The/Singles  
~/Music/Category/Artist, The/EP  
~/Music/Category/Artist, The/Album name - 2016 [Vinyl]  

★ 4th level ★  
~/Music/SoundTracks/Album name - 2016 [Vinyl]/CD1~subtitle/01. Track.flac  
~/Music/Various/Album name - 2016 [Vinyl]/CD1~subtitle/01. Track.flac  
~/Music/Category/Artist, The/Compilations/Album name - 2016 [Vinyl]  
~/Music/Category/Artist, The/Singles/Album name - 2016 [Vinyl]  
~/Music/Category/Artist, The/EP/Album name - 2016 [Vinyl]  
~/Music/Category/Artist, The/Album name - 2016 [Vinyl]/CD1~subtitle  

★ 5eme level ★  
~/Music/Category/Artist, The/Compilations/Album name - 2016 [Vinyl]/CD1~subtitle  
~/Music/Category/Artist, The/Singles/Album name - 2016 [Vinyl]/CD1~subtitle  
~/Music/Category/Artist, The/EP/Album name - 2016 [Vinyl]/CD1~subtitle  
~/Music/Category/Artist, The/Album name - 2016 [Vinyl]/CD1~subtitle/01. Track.flac  

★ 6eme level ★  
~/Music/Category/Artist, The/Compilations/Album name - 2016 [Vinyl]/CD1~subtitle/01. Track.flac  
~/Music/Category/Artist, The/Singles/Album name - 2016 [Vinyl]/CD1~subtitle/01. Track.flac  
~/Music/Category/Artist, The/EP/Album name - 2016 [Vinyl]/CD1~subtitle/01. Track.flac  


## Available settings :  
$set(_separateByTypeInArtistFolder,1)
> If activated, album are separated by type in artist folder (Album/Single/Compilation etc...)

$set(_separateAlbum,0)
> If activated, albums will go into "artiste/albums/album name". Personally i prefer keeping all albums at root of artist folder.

$set(_useMusicBrainzStyleForVinylTrack,1)
> If activated, vinyl track number will use musicbrainz style (A1/A2/B1...).

$set(_useSubDiscFolder,1)
> If activated, multi-disc will use a sub-folder (Album name/CD1/...), otherwise CD number will be after album name.

$set(_mergeDiscWhenNotUsingSubfolder,0)
> If activated, and subfolder for disc disabled, multi-disc will reside in the same folder. To prevent having track unordered (eg. track 01 of CD1/CD2 at top in folder listing), disc number will be prepend to track number (101. Supermusic / 201. Extramusic)

$set(_showDiscSubtitle,1)
> If activated, subtitle will be displayed next to CD number

$set(_nameForTypeCD,CD)  
$set(_nameForTypeVinyl,Disc)
> Name of disc tag when having multi-disc and using useSubDiscFolder or not using useSubDiscFolder/mergeDiscWhenNotUsingSubfolder (Albert/Superdisc/CD1, Albert/Superdisc [CD1], Albert/Superdisc/Disc1, Albert/Superdisc [Disc1])

$set(_orderTypeForRoot,1)
> Use 1 to to have folder at root of your music dir ordered by category, directly scraped from last.fm with last.fm.ng.
> Use 2 to to have folder at root of your music dir ordered by artist initial (#, A/Arthur, B/Benny)

$set(_orderTypeForArtist,2)
> Use 1 to have artist folder use first letter of first name for ordering (Avril Lavigne)
> Use 2 to have artist folder use first letter of last name for ordering (Lavigne, Avril)

$set(_albumSubFolder,Albums/)  
$set(_singlesSubFolder,Singles/)  
$set(_epSubFolder,EP/)  
$set(_broadcastSubFolder,Broadcast/)  
$set(_otherSubFolder,Others/)  
> Name of the different sub-folder used when <_separateByTypeInArtistFolder> is active

$set(_compilationsSubFolder,Compilations/)
> Name of the compilations sub-folder (compilation who belong to artist, see below for various compilation)

$set(_soundTracksFolder,SoundTracks/)  
$set(_variousArtistsFolder,Various/)
> Name of SoundTrack & Various artist folder

---

## Further improvement
- When renaming 2 Disc of same album with different source (for example CD/Digital), we end-up with 2 different folder, each one containing a CD. It's not problematic, but may be annoying for someone.
- Slash keep to be replaced with underscore, i've not found working solution for now
- Add setting to hide media type
- Possibility to add status
- Add setting to hide year
- A way to place some element (like year before folder name etc...) in a easy fashion

---

## Thanks to
**avibrazil for his filter**
https://github.com/avibrazil/picard-scripting