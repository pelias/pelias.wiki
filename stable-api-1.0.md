Toward a Stable 1.0 API
========================
# Background
Web API's are tough things to change. It's not like working with your colleagues where everyone's boss just mandates a change. Instead, if we change how procedures are called or how data is serialized, other people's systems break. Our users systems break, and their users experiences and systems break. The slightest change has tremendous ramifications and vast costs, both to our users, and our future prospects. There's no [surer way of losing a developer](https://encrypted.google.com/search?hl=en&q=%22abandon%20developer%20community%22#hl=en&q=abandon+developer+community) than ending an API than failing to provide a suitable replacement, a suitable migration path, ample communication, and reasonable time to upgrade for a hosted service.

All things we want to avoid.

Also we want to make this great, stable, easy to use, and above all else tremendously useful.

Doing this right will take some time and consideration, thinking through the system we have now, the system we believe we will have a year from now (and beyond), and how much of the inner workings of our system makes sense to expose to our users.

# The Work So Far
Already Pelias is one seen as one of the leading emerging candidates for OSM geocoding.

For a discussion of different kinds of geocoding, please see the excellent [Geocoding Use Cases](Search-Quality#use-cases) started by [Peter](https://github.com/insertcoffee).

# Requirements for V1

## High Level

- API calls well-designed and well-named for today's featureset, but anticipating the next set of features and data we wish to enable.
- Responses enable immediate use of Pelias data by Erasermap, but anticipates normalized 

- Compatibility with [GeocodeJSON-Spec](https://github.com/yohanboniface/geocodejson-spec) (desired, but work in progress)

## Specifics
### Deprecate terminology `search` in place of something more specific (SUGGESTION)
_search_ has a lot of connotations. [harish's `search` vs `find` endpoints - one for geocoding, one for asking questions a la global gazetteer].

### The Successor to `/search`
Same functionality. Shiny new name. Maybe.

#### Rename `?input=` to something more specific
`?q=` tends to be the most common syntax. Common to Lucene & other geocoders.

#### Geobias
Reintroduce the capacity for geobias (via lat/lon or "zoom") to use query mixing and intelligently .

### `/doc` endpoint (DISCUSSION)
The `/doc` endpoint enables a user to request the underlying document for a given place from Elasticsearch. Calls to `/doc` are inherently ephemeral as a rebuild of the index _may_ lead to a different ID for the same document (IDs are unstable).

*QUESTION:* What is a better name for this thing? Ideally one that's not as expose-the-databasey.
- `/place`
- `/location`
- `/venue`

*QUESTION:* Given that document ID's are unstable/ephemeral at this time, but that with The Gazetteer as a part of our ecosystem in the coming year, we'll have stable ID's for many (but not all) of these places, how do we want to handle the concept of these links to additional information? Is there a syntax we can use to give users access to the full information we have on a place, but also establishes the ephemeral nature of the links (and the validity of those IDs)? Is there a syntax that we can use to establish when there is a permanent link/ID as opposed to an ephemeral one?


## New Features (DESIGNED)
These are things we don't need to implement today but should design now to establish usage patterns and reserve keywords for future functionality.

### Component Filtering (new)
Introduce new feature to enable restricting results using named administrative areas. This means using the simplified taxonomy, folks can limit their search based on 1:1 text matches from the reverse geocoder, rather than relying on spatial search.

This is tremendously useful for when some data is structured (e.g. a web form with `City, State, Country` as separate fields), the user has already run some [geoparsing](https://en.wikipedia.org/wiki/Geoparsing) on free text, or the dataset is known to be limited to a certain named place (e.g. a particular country).


Other Examples:
- [Google Geocoder](https://developers.google.com/maps/documentation/geocoding/#ComponentFiltering) | Component Filtering
- [Here](https://developer.here.com/rest-apis/documentation/geocoder/topics/example-geocode-find-address-qualified-info.html) | Qualified Input

### Query ID's for each search set
TK TK

Necessary Precursor to batch geocoding


# Current Use Patterns
## Mapzen Android Apps
The two Mapzen Android apps, [Open by Mapzen](https://github.com/mapzen/open) and [Eraser Map](https://github.com/mapzen/eraser-map) both use the [Pelias Android SDK](https://github.com/mapzen/pelias-android-sdk) created by the one and only Chuck Greb. The SDK exposes most of the current system's features, but is primarily designed to offer Android developers easy local search with suggested keywords/typeahead (akin to the [Leaflet Geocoder](https://github.com/pelias/leaflet-geocoder) in the browser).

These apps both compose search results by combining elements of a returned result's properties. Any renaming of a response's properties will require (at least) a changing of the elements called in the API and a deprecation of the current names for those methods/variables in the SDK.

As of today the SDK exposes the following fields to an android developer:
- Latitude
- Longitude
- TEXT
- TYPE
- ID
- ALPHA3
- COUNTRY_NAME
- ADMIN1_ABBR
- ADMIN1
- LOCAL_ADMIN
- NEIGHBORHOOD
- LOCALITY
- ADMIN2

## Mapzen Web Maps

## Current Third Party Users
At present there is no way to identify or contact external developers using the Pelias service.


# General Notes
We have a standard way of accepting lat, lons. They behave one way. We have a single expected way bounding boxes behave. We also offer a specific bounding box syntax for declaration of components.

- We're not supporting anything other than WGS84

- Return distance if lat/lon is given

- Return street intersection

- Return result quality

- JSON in the query to specify things like bbox, latlon (where things can be intuited)
<code>
latlon=23,42

vs

latlon = {
"lat" : 23,
"lon" : 42
}