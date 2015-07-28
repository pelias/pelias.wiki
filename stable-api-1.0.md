Toward a Stable 1.0 API
========================
# Background
Web API's are tough things to change. It's not like working with your colleagues where everyone's boss just mandates a change. Instead, if we change how procedures are called or how data is serialized, other people's systems break. Our users systems break, and their users experiences and systems break. The slightest change has tremendous ramifications and vast costs, both to our users, and our future prospects. There's no [surer way of losing a developer](https://encrypted.google.com/search?hl=en&q=%22abandon%20developer%20community%22#hl=en&q=abandon+developer+community) than ending an API than failing to provide a suitable replacement, a suitable migration path, ample communication, and reasonable time to upgrade for a hosted service.

All things we want to avoid.

Also we want to make this great, stable, easy to use, and above all else tremendously useful.

Doing this right will take some time and consideration, thinking through the system we have now, the system we believe we will have a year from now (and beyond), and how much of the inner workings of our system makes sense to expose to our users.

# The Work So Far
Already Pelias is one seen as one of the leading emerging candidates for OSM geocoding. Which means we've got to exceed the hype.

For a discussion of different kinds of geocoding, please see the excellent [Geocoding Use Cases](Search-Quality#use-cases) started by [Peter](https://github.com/missinglink).

# Requirements for V1

## High Level

- API calls well-designed and well-named for today's featureset, but anticipating the next set of features and data we wish to enable.
- Responses enable immediate use of Pelias data by Erasermap, but anticipates normalized uses over the next year or so in the areas of traditional forward geocoding, batch geocoding (both real-time and queued), polygon-based results (for places and hierarchies), etc.
- Compatibility with [GeocodeJSON-Spec](https://github.com/yohanboniface/geocodejson-spec) (desired, but work in progress)

## Your Useful Tools for Navigating This Document
There are a few adjacent documents that lay out these proposals in different ways:

- [API Design Spreadsheet](https://docs.google.com/a/mapzen.com/spreadsheets/d/1lwtHT0-l-0gzYKdTKx8cZysnEMZKq2vASf0buyieSaI/edit?usp=sharing) is a design document laying out the changes we're looking to make to endpoints & parameters. This is the cleanest way of seeing the proposed changes.
- [GeocodeJSON-spec repository](https://github.com/geocoders/geocodejson-spec) is an effort to create a standard geocoder response format started by [Yohan Boniface](https://github.com/yohanboniface) of the [Addok](https://github.com/etalab/addok) address geocoder & formerly of the [Photon](https://github.com/komoot/photon) Elasticsearch geocoder. As this is a new standard, we're likely to finalize before they do, so we'll have to do our best keep our output aligned to both the standard, but also to our emerging Mapzen taxonomy being designed for the [Who's on First Gazetteer](https://github.com/mapzen/theory-whosonfirst/blob/master/PLACETYPES.md) for interoperability within Mapzen's products.
- [Who's on First Gazetteer](https://github.com/mapzen/theory-whosonfirst) Read through the theory document. It's a preview of the future.

## Specifics

### API Calls
#### Notes about the format
API calls have been broken up into 4 different categories across all endpoints:
- Score
- Scope
- Format

The *Score* is the core context being searched for. In `/search` that's the `input` text or `category`, while in `/reverse`, it is the `lat/lon`. This is the required input that drives the search.

The *scope* limits the scope of the query. For `/search` and `/reverse` these are the additional elements that control how we consider results. e.x. `category` and `lat/lon` are the *context* for `/search`.

The *format* controls how it is displayed, not (necessarially) affecting the content itself of the search.

*Privacy* controls how the system will treat data from this particular query with respect to logging and analysis.

There will of course be some epistemological inconsistencies. Such is life. We will debate them and surface them.

#### Enpoints

| __GET__ | __`/search`__ |
| --- | --- |

##### Parameters

| __name__ | __other names__ | __type__ | __impacts__ | __description__ |
| --- | --- | --- | --- | --- |
| `text` | `q`, `query` | `string` |  _score_ | linguistic search query |
| `extent` | `geobias`, `area` | `object` | _scope_ | object indicating the geographic scope |
| `extent.lat` | `y` | `number` | _scope_ | latitude of the center point |
| `extent.lon` | `x` | `number` | _scope_ | longitude of the center point |
| `extent.radius` | `distance` | `number` | _scope_ | search radius from center point. __ONLY__ w/ center point |
| `extent.min_lat` | `bottom` | `number` | _scope_ | bbox component |
| `extent.max_lat` | `top` | `number` | _scope_ | bbox component |
| `extent.min_lon` | `left` | `number` | _scope_ | bbox component |
| `extent.max_lon` | `right` | `number` | _scope_ | bbox component |
| `extent.strict` | | `boolean` | _scope_ | indicates whether the results should be strictly limited to the extent, or if the extent should be used to surface results closer to it, but not limit to the area |

##### NOTES
__Input__
> Rename `?input=` to something more specific
> `?q=` tends to be the most common syntax. Common to Lucene & other geocoders.

__Geobias__
> Reintroduce the capacity for geobias (via lat/lon or bbox) to use query mixing and intelligently enable/disable it via the `strict` boolean.
>
> //TODO ESPLAIN THIS BETTER

#### ENDPOINT: `/reverse`

> missing

#### ENDPOINT: `/suggest`
We're bringing it back!

Open question here is which of the `/search` calls do we feel are appropriate to support?


#### ENDPOINT: `/doc` endpoint
The `/doc` endpoint enables a user to request the underlying document for a given place from Elasticsearch. Calls to `/doc` are inherently ephemeral as a rebuild of the index _may_ lead to a different ID for the same document (IDs are unstable).

*QUESTION:* What is a better name for this thing? Ideally one that's not as expose-the-databasey.
- `/place`
- `/location`
- `/venue`

#### ENDPOINT: `/feedback`
POST or PUT your way to a JSON blob of unhappy results.

*QUESTION:* What is the minimum viable metadata schema we should collect? How do we tie it to results?


### Response Document


## New Features (DESIGNED)
These are things we don't need to implement today but should design now to establish usage patterns and reserve keywords for future functionality.

### Response element Filtering (new)
Introduce new feature to enable restricting results using named administrative areas. This means using the simplified taxonomy, folks can limit their search based on 1:1 text matches from the reverse geocoder, rather than relying on spatial search.

This is tremendously useful for when some data is structured (e.g. a web form with `City, State, Country` as separate fields), the user has already run some [geoparsing](https://en.wikipedia.org/wiki/Geoparsing) on free text, or the dataset is known to be limited to a certain named place (e.g. a particular country).


### Query ID's for each search set
TK TK

Necessary Precursor to batch geocoding

## TBD's
* [HTTP Response codes](http://httpstatusrappers.com/index.html)
* Specifics of content
* how to version the API
* Implementation of [DO NOT TRACK](http://donottrack.us/) (via header & query parameter)


# Current Use Patterns
* mapzen android apps
* leaflet geocoder
* mapzen web Maps
* indeterminate third party users
 * when we deprecate the API do we make the first search response a message to upgrade the API version, as a place?

# Discussion Points
## GET only or GET + POST
Lots of this introduces complex query syntax. How best to enable this? Should requests be made as JSON objects sent as `POST` requests, as they'll have to be for batch geocoding anyway? Or do we enforce a `GET` only API so all queries can be made in the URL without having to resort to CURL-ing?

## JSON in the GET

## Stable ID's

## GeocodeJSON-spec Compatibility

## Geometry in the documents (and reverse geocode search)

## HERESEY! GeoJSON has no links and makes hypermedia APIs hard. How do we make links and link-rels a part of how this plays nice?


# General Notes
We have a standard way of accepting lat, lons. They behave one way. We have a single expected way bounding boxes behave. We also offer a specific bounding box syntax for declaration of components. All syntax and use is standardized across the API. No two endpoints behave differently with expected parameters.

- We're not supporting anything other than WGS84