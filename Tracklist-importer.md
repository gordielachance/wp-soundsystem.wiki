## Advanced Settings

Depending of the document imported, you will eventually need to fill manually some _selectors_ that will be used to fetch the tracks.

The way those selectors re formatted depends of the **Content-Type** of the document :

* **HTML:** use a CSS (or an XPATH) selector, for example:

> * Playlist
>     * Tracks Selector
>         * Path: `.section-cqct .row .square-item`
> * Tracks
>     * Artist Selector
>         * Path: `.title .name`
>     * Title Selector
>         * Path: `.title .description`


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