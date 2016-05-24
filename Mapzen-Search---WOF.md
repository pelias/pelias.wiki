# Connecting the dots between Mapzen Search and WOF data

Mapzen Search now returns WOF ids for all records imported from WOF.
Armed with those ids, users can obtain polygon data in a variety of ways.

Here's an example of how you would go about it.

### Step 1: Search for a place
It's important in this situation to limit your search results to WOF using the `sources` parameter.
So let's search for Manhattan, for example. (insert your own `api_key`)

https://search.mapzen.com/v1/search?sources=wof&text=london&api_key=search-xxxxx

The top result for that query will look as follows:

```javascript
{
  type: "Feature",
  geometry: {
  type: "Point",
  coordinates: [
      -0.125422,
      51.501581
    ]
  },
  properties: {
    id: "101750367",
    gid: "whosonfirst:locality:101750367",
    layer: "locality",
    source: "whosonfirst",
    source_id: "101750367",
    name: "London",
    confidence: 0.959,
    country: "United Kingdom",
    country_gid: "whosonfirst:country:85633159",
    country_a: "GBR",
    macroregion: "England",
    macroregion_gid: "whosonfirst:macroregion:404227469",
    region: "City of Westminster",
    region_gid: "whosonfirst:region:85684061",
    locality: "London",
    locality_gid: "whosonfirst:locality:101750367",
    label: "London, England, United Kingdom"
  },
  bbox: [
    -0.4984345,
    51.297207,
    0.27894,
    51.6843015
  ]
}
``` 

We should pay particular attention to the `source_id` property, which in the above example is set to `101750367`. That is the WOF id for London. Now we can use that id to locate the additional details pertaining to London.

### Step 2: Fetch WOF geometries
There are several ways to explore the WOF data set.

##### Visually browse
Browse the record details visually using the Spelunker tool: https://whosonfirst.mapzen.com/spelunker/id/101750367

*Note the source_id has been appended to the following url: `https://whosonfirst.mapzen.com/spelunker/id/`*

##### Fetch raw geojson
You can request the raw geojson data from here: https://whosonfirst.mapzen.com/data/101/750/367/101750367.geojson

For more details on how the ids are split up into the properly formatted url, see [here](https://whosonfirst.mapzen.com/data/).

>The current model is to split a Who's On First ID in 3-number chunks representing nested subdirectories, followed by filename consisting of the ID followed by .geojson.
>
>For example the ID for `Montréal` is `101736545` which becomes `101/736/545/101736545.geojson`.
