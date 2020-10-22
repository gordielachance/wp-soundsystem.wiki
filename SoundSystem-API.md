Alongside with the [WP SoundSystem](https://www.spiff-radio.org/wordpress-soundsystem-plugin/) plugin, an [API](https://github.com/gordielachance/wp-soundsystem-api-ror) has been developed in Ruby.

It was originally built to add a **tracklist importer** feature to the WP SoundSystem plugin, by getting standardized datas from various music services like Spotify, Last.fm, Musicbrainz, and many more – it even works with your own CSS selectors !

It is also used by the plugin to **get playable audio sources automatically** for a track (Youtube, Soundcloud, …), etc.

If you have installed the [WP SoundSystem](https://www.spiff-radio.org/wordpress-soundsystem-plugin/) plugin, or if you are developing a music app, you definitely want to get an API key !

It took a huge amount of time to develop both the API and the plugin.
While the WP SoundSystem plugin is free, this API isn’t: it is a way to try to monetize all the work done, to keep the project alive.

The actual price is **50$/year**.
Test it first! Get a **free demo day** by giving the plugin a rating on [wordpress.org](https://wordpress.org/support/plugin/wp-soundsystem/reviews/).

By buying an API key, you **do** understand that some features of this API depend on external services, and might stop or evolve.  
We will do our best to offer you the best experience possible.

Just [contact me](https://www.spiff-radio.org/?p=180238) if you have any questions, or pay what you need [here](http://bit.ly/gbreant), and I'll create your API key.

Thanks !

PS: The _WP SoundSystem plugin_ WILL work fine without API key. It just adds some nice features, and it is a way to support the work done – hundred of hours – , and to ensure its durability.

## Endpoints

* `/importers` (no auth needed) : get a list of the available importers
* `/importer` (no auth needed) : get a single importer.  Parameters : `url` or `slug`. Can  be used to test if a tracklist URL is supported for import.
* `/auth/token` get the token required to make an API request
* `/auth/userdata` get datas on the current user
* `/tracklist/import` import an URL and returns a [JSPF](http://www.xspf.org/jspf/) tracklist. Parameters : `url`; optionnals parameters: `options`.
* `/track/links` gets the URLs of playable sources for a track. Parameters : `spotify_id`

### V2

* `v2/importers` _GET_ (no auth needed) : Get a list of the available importers
* `v2/importer` _GET_ (no auth needed) : Get a single importer.  Parameters : `url`.  Can  be used to test if a tracklist URL is supported for import.
* `v2/auth/token` _POST_ Get the token required to make an API request
* `v2/auth/userdata` _GET_ Get datas on the current user
* `v2/tracklist/import` _GET_ Import an URL and returns a [JSPF](http://www.xspf.org/jspf/) tracklist. Parameters : `url`; optionnals parameters: `options`.
The _pagination_ property received in the results can be sent back as an option to the endpoint to get tracks from the next page.
* `v2/track/search` _POST_ Returns a JSPF track from another music service. Parameters : `track` ([jspf](http://www.xspf.org/jspf/)), service (musicbrainz|spotify)
* `v2/track/links` _POST_ Returns some links for this track, including Spotify URL, etc. Parameters : `track` ([jspf](http://www.xspf.org/jspf/))
