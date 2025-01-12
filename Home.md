# Welcome to the Mezzmo TV Show Trailers Channel wiki!

## A brand new Mezzmo channel with a client / server architecture based upon the [Mezzmo Movie Trailers 2 Channel](https://github.com/jbinkley60/MezzmoMovieTrailer/wiki)

**This Wiki page is still under construction.  Please check back often for the latest updates**

### Overview

[Mezzmo Windows](http://www.conceiva.com/products/mezzmo/default.asp) is a powerful and flexible media server that lets you stream all your media (videos, music and photos) to your devices and web inside your home and outside your home. Install it onto your PC or laptop and start streaming all your files in minutes!  

The Mezzmo TV Show Trailers Channel is database driven, is much faster than normal channels which pull data directly from the Internet, provides for local high quality trailer downloads and many other unique features.  The client can run in a scheduled batch mode, to download new trailers and update the trailer database,  making this totally hands free.   

[Mezzmo channels](https://github.com/jbinkley60/MezzmoKodiPlugin/wiki/Mezzmo-Server-User-Guide#adding-online-channels) are server side solutions which can provide extended functionality to all Mezzmo clients without adding any software or making any changes to the clients.  These include Kodi, Roku, Android and other Mezzmo clients.  

This new Mezzmo TV Show Trailers channel, like the original version, is powered by [The Movie Database](https://www.themoviedb.org) (TMDB).  It will download, via the client, high quality trailers for the 4 major TMDB movie categories:

[Popular](https://www.themoviedb.org/tv) <br>
[Airing Today](https://www.themoviedb.org/tv/airing-today) <br>
[Currently airing](https://www.themoviedb.org/tv/on-the-air) <br>
[Top Rated](https://www.themoviedb.org/tv/top-rated) <br>


You might be wondering what makes this different than other trailer solutions ?  This is a server driven solution which provides an unparalleled level of automation and doesn't requires touching each client to install and maintain software.  When accessing the Mezzmo TV Show Trailers Channel via a Kodi client running the [Mezzmo Kodi Addon](https://github.com/jbinkley60REJECT/MezzmoKodiPlugin/wiki), you can even launch directly into playing a Mezzmo TV Show Trailers channel movie directly from the context menu.  The Mezzmo Kodi addon searches your Kodi database and presents a Mezzmo Show TV Episodes to view a listing of all episodes and pull the actor information from your Kodi library, if the TV Show series is in your Kodi library.  The is an unparalleled level of Kodi integration.     


***

### What's New ?

October 21, 2024

- **v1.0.6 Bug fix and feature update <br>**
Fixed new fetch counter limit bug where limit could be reached incorrectly  <br>
Updated client code to support Windows 64 exe format  <br>
Added Windows x64 release format for client along with native Python <br>

September 9, 2024

- **v1.0.5 Bug fix update** <br> 
Fixed a bug where the Airing Today and Currently Airing TV Show categories were not honoring the configuration trailer keep limit setting. <br>
Fixed a bug where an exception error would occur if a trailer file being deleted, during the limit checking, didn't exist on disk and had a non-ASCII character in the file name which couldn't be encoded by the local computer code page.  This would cause the number of trailers to exceed the config file limit setting.  <br>

August 19, 2024

- **v1.0.4 Bug fix and feature update** <br>
Updated yt-dlp.exe to eliminate warning messages <br>
Added automatic yt-dlp.exe update checking/updating to the latest version <br>
Added setting to limit the maximum number of new trailers per category to fetch per run <br>

March 29, 2024

- **v1.0.3 Bug fixes** <br>
Fixed API key issue causing 401 errors from TMDB  <br>
Updated yt-dlp.exe to a new version to fix other You Tube errors  <br>
Updated format parsing to handle newer You Tube formats  <br>

December 18, 2023

**- **v1.0.2 Improved automation update <br>
Added feature to trim database history table to 1000 lines and the logfile to 15000 lines automatically getting to 100% completely maintenance free running when running as a scheduled task <br>
Modified the total fetch counter to be for the last 30 days to align to the automatic pruning of the history table <br>


***


### Features

* Get current TMDB TV Show trailer information for Popular, Airing Today, Currently Airing and Top Rated TV Shows
* Download TV Show trailers and TV Show artwork for local playback through your Mezzmo server
* User selectable feature of 480P, 720P or 1080P quality trailers (if available, otherwise best quality available)
* Automatically move trailers to designated location (i.e. NAS, local disk etc.)
* Option for how many TV Show trailers to keep for each category (1-100) or unlimited
* Automatic skipping of TV Shows with no trailer files
* Configuration setting for the TV Shows preferred origin country
* Automatic Kodi database search for existing episodes and actor information
* Option to set output trailer output format to mp4 or mkv 
* Full detailed logfile
* Full Mezzmo TV Show Trailers Channel statistics
* Check and remove orphaned TV show trailer files 
* CSV export of trailer information and checker history 
* Command line backups of Mezzmo TV Show Trailers Channel database
* User ability to clear trailer information by TV Show category
* Client software now available in both native Python and Windows x64 exe formats - **New** 


<br>
<br>
<br>

Powered by TMDB

![tmdb_logo](https://github.com/user-attachments/assets/dcad6703-dc82-49f2-ad6b-9b1c1cc126db)




