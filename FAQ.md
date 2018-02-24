# Frequently Asked Questions
* How can I get in touch with you?
   * _Feel free to send us an email to torschiffeins@gmail.com_

## Application usage

* Does this music player even work?
   * _This is not a music player. It is a remote control application for the [Music Player Daemon](http://www.musicpd.org) (MPD). If you are looking for a good music player checkout [Odyssey](https://github.com/gateship-one/odyssey)_

* I can not connect to my MPD server because of error: ACK [3@0] {password} incorrect password, what to do?
   * _If you provide a wrong password MALP will abort the connection attempt. Make sure to provide the correct password or no password at all to fallback to MPDs default permission_

* How can I use MPDs remote streaming capability?
   * _Enable the option "Enable streaming from server" under the server profile and enter a valid streaming URL. Afterwards you can start streaming from the NowPlayingViews menu_

* Where can I find the current playlist of MPD?
   * _Swipe up the bar at the bottom (NowPlayingView) and tip on the list icon at the top_

* Where can I find saved playlists, server properties, server profiles or a search function?
   * _Swipe from the left border of your screen. A wild navdrawer will appear ;)_

* How can I update my MPD library?
   * _You can update the whole library from the server properties view. Alternatively you can use the file browser to select the folder from which you want to start an update. The option is hidden in the menu (right top icon) of the currently shown directory._

* Can I jump to the artist or album that is currently playing?
  * _You can, by clicking and holding the finger on the currently playing song in the playlist. Select the right menu item from there._

* My music library looks chaotic in M.A.L.P.?
   * _M.A.L.P. is designed to work best with MusicBrainz tagged libraries. Try using [MusicBrainz Picard](https://picard.musicbrainz.org/)_

* M.A.L.P. shows wrong artist images in the library, why?
   * _This can occur if the "Use AlbumArtist tag" option is enabled in the setting. This is a technical limitation of the database queries to MPD (Albumartists grouped with Musicbrainz tags). M.A.L.P. tries to correct this as good as possible. If it annoys you too much, disable the AlbumArtist option in the preferences._

* Where can I find technical information about the song being played?
   * _Swipe the cover image in the NowPlayingView up. There you can find the bitrate, channel count and bit resolution, samplerate of your music file._

* How can I switch MPD outputs?
  * _You can either hold the speaker symbol of the NowPlayingView and toggle/switch to a certain output. Another way is to use the output list from the server properties view._

* What is the minimum version of MPD?
  * _MPD is supported from version 0.14 upwards_

* I bought streaming device XYZ and it does not work correctly with M.A.L.P., what should I do?
  * _Ask your device manufacturer which MPD version they are using and request the source code (in compliance with the GPL license), with this you can open an issue or contact us via mail_

* Does M.A.L.P. work with [Mopidy](https://www.mopidy.com/)?
   * _It may or may not. Mopidy has a [history](https://www.github.com/mopidy/mopidy/issues/1315) of mimicking the MPD protocol with some errors that can result in misbehavior. Please open an issue but state that you are using Mopidy!_

* Does M.A.L.P. work with [Volumio](https://volumio.org/)?
   * _It may or may not. If it does not, please do not open bug reports!_

* How can I use "local HTTP covers"?
  * _Local HTTP covers can be activated on a per profile basis in the settings dialog for a MPD server profile. M.A.L.P. will try to fetch local HTTP covers before trying the selected album art provider. You can enter a cover URL in the server profile %d will be replaced by the path of the song playing. Bulk downloading is supported for the currently active profile._

* Where is artwork being downloaded from?
   * _As a default M.A.L.P. tries to load album covers from [MusicBrainz](http://www.musicbrainz.org) and artist images from [FanartTV](http://www.fanart.tv)_

* What is the meaning of M.A.L.P.?
   * _This quest should be solved by the reader alone :)_

## Contributing
* How should I post an issue?
   * Issues should only always contain the following information:
      * Android version
      * Device Manufacturer and model
      * Version of M.A.L.P.
      * Version of MPD
      * What did you do to get to the issue
   * Logcat snippets are always welcomed

* Can I use services that provide a reward (e.g. cryptocurrencies) for opensource contributions to open my issue?
   * _No! We will just close the issues without paying any attention to it._

* Can I help to translate M.A.L.P.?
   * _Sure! We always welcome new translation contributions! Feel free to contact us about it or just open a Pull Request with a new translation_

* I want to change the UI, should I just do it and open a Pull Request?
   * _No! We like the user interface the way it is. Before changing it contact us, sometimes we get used to non-intuitive things and are willing to change things_

* I want to add new features to M.A.L.P., should I just implement them?
    * _Also no! Just ask us first, to ensure they are implemented the way other features are implemented and fit well in the existing source code._