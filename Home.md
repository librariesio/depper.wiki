Welcome to the depper wiki!

## Ingestors

Ingestors read remote package data source, get the list of new/updated releases from those sources, and then generate release processing events for Libraries to investigate later.

### PyPI

PyPI ingests new packages from two sources, the [XML RPC endpoint](https://warehouse.pypa.io/api-reference/xml-rpc.html#changelog-since-with-ids-false) and the [RSS endpoints](https://warehouse.pypa.io/api-reference/feeds.html).

#### XML RPC endpoint

The XML RPC endpoint publishes change events to the PyPI repository. We care about three of these types of events:

* "add release"
* "yank release" -- Make a release invisible to listings, but still available for download
* "remove release" -- Remove a release from listings and make it unavailable for downloads

Once we receive an event we care about, we place that event's information onto the queue for processing.

#### RSS endpoints

There are two RSS endpoints that deliver continuous package update information, and one endpoint used to load detailed release information about packages.

##### New PyPI packages

We parse each feed entry to get the name of the new package, then we retrieve detailed release information about that package and queue a new event for each found release.

##### PyPI package updates

Each feed item contains the package name and new release version, as well as the published date for that release. We queue a new event for each package update.