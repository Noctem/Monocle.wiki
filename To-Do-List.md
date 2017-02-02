* Add tests and expand the Travis settings
* Port web.py from Flask to [Sanic](https://github.com/channelcat/sanic)
* Optionally display Pokémon with unknown expiration times (on a separate layer)
* Better config handling
  * Allow providing config location as an argument
  * Don't bundle it in package installations
* Improve web UI and UX
  * If you have good taste, determine what the prettiest [leaflet provider](https://leaflet-extras.github.io/leaflet-providers/preview/) is and suggest it as the default
  * Reduce lag from displaying many items
  * Test [GoogleMutant](https://gitlab.com/IvanSanchez/Leaflet.GridLayer.GoogleMutant) and provide instructions if it works well.
* Improve DB performance with web interface
  * caching, indexing, and different queries are all worth exploring
* Add support for more notification services
  * especially Discord, Facebook, and Boxcar.
* More options for notification decisions
  * like IV required per Pokémon
* Better config handling
  * Allow providing config location as an argument
  * Don't bundle it in package installations
* Improve performance and code quality wherever possible.
* More and better documentation.