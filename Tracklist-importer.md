## How to import a tracklist ?

WP Soundsystem can import a remote playlist and even keep it synced with its source - which might be very interesting for radios, for instance.
You might find this difficult to accomplish on the first time, but in fact it's quite easy.

* go to **music > radios > add new**.
* in the **tracklist importer** metabox, paste the URL of your playlist, then save the post.  _Note that importing remote playlists requires a premium account.  Free users can still import local files._
* when reloading, your tracklist should be imported.
* If you don't need the radio features (stay synced with te remote source), you can now convert the radio to a _static_ playlist by clicking the **stop sync** button under the tracklist header of the radio.

## Importers
We do support importing tracklists from various services including Spotify, Last.fm, Deezer, Musicbrainz...  
They all have some specificities and limitations.

**Spotify**

Imports are limited to 100 tracks.  
It _is_ technically possible to import all tracks but this would require some work.

## Advanced Settings

Most of tracklists (from Spotify, Deezer, [XSPF](https://www.wikipedia.org/wiki/XSPF), and many more) will be imported without any user action, but some documents will require you to fill some settings that will be used to fetch the tracks.

You will need to fill selectors for [HTML](https://www.wikipedia.org/wiki/Hypertext_Markup_Language),[JSON](https://www.wikipedia.org/wiki/Hypertext_Markup_Language) and [XML](https://www.wikipedia.org/wiki/XML) documents, and the way those selectors are formatted depends of their **Content-Type**.  

* **HTML:** use a CSS (or an XPATH) selector, for example:

> * Playlist
>     * Tracks Selector
>         * Path: `.section-cqct .row .square-item`
> * Tracks
>     * Artist Selector
>         * Path: `.title .name`
>     * Title Selector
>         * Path: `.title .description`

With HTML content, an extra _attribute selector_ field will be available after the _path selector_ (if you use CSS).

* **XML:** use an XPATH selector, for example:

> * Playlist
>     * Tracks Selector
>         * Path: `//playlist//trackList//track`
> * Tracks
>     * Artist Selector
>         * Path: `.//creator`
>     * Title Selector
>         * Path: `.//title`

* **JSON:** use a list of comma-separated keys, for example:
> * Playlist
>     * Tracks Selector
>         * Path: `items,tracks`
> * Tracks
>     * Artist Selector
>         * Path: `artists,0,name`
>     * Title Selector
>         * Path: `name`