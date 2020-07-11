## Importers
We do support importing tracklists from various services including Spotify, Last.fm, Deezer, Musicbrainz...  
They all have some specificities and limitations.

**Spotify**

Imports are limited to 100 tracks.  
It _is_ technically possible to import all tracks but this would require some development.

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