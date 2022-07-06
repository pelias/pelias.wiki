**note**: this feature has been integrated and the most up-to-date list of the current taxonomy can be found in the [mapping files](https://github.com/pelias/openstreetmap/blob/master/config/category_map.js)

**stats**: can be found here https://gist.github.com/missinglink/bc9d5a751d83158b892f

# Taxonomy

This proposal is an attempt at categorizing and classifying places-of-interest in order to facilitate the building of industry and interest specific geocoders.

The aim is to be able to provide geocoders which focus on eating/drinking or public transport, at the time of writing this is not currently possible as the only methods of filtering data are by fulltext matching, origin dataset and geography.

Introducing a taxonomy will give end users much more powerful filtering operations to achieve results for queries like '10 nearest bars' and the airport geocoder you see on popular travel sites such as skyscanner and kayak.

## Motivation

### Sorting

In order to weight 'important' places higher than 'less important' places we need to establish which entries are more 'valuable' to the end user and show them higher up in the results list.

For example, when a user searches for 'bahnhof' (de:train station) it would be ideal if the 'hauptbahnhof' (de: central train station) appeared more promintently than other entries.

Another example is typing the name of a suburb, eg: 'soho', it would be ideal if the entry for the neighborhood 'soho, nyc' and landmarks such as 'soho square' appeared higher in the results than retail stores with a similar name, eg. 'soho shoes'.

Currently we can only weight records and sort results according to the dataset from which they were sourced (and population counts for some admin areas).

We need a way of tagging individual entries within each dataset against a common taxonomy in order to adjust the sorting of results at query time.

### Filtering

In order to filter results based on their classification we need to first establish what is a 'transport' place, what is a 'food' place etc. so that we can request those places to be included/excluded from the search results.

For example, if a user simply requires an autocomplete for the airports in the world they could elect to include only 'airport' places.

Filtering is also particularly useful for reverse place geocoding where a user could request '10 nearest eateries' or 'the nearest police station'

## Existing place taxonomies

This proposal is based off 5 established place classification taxonomies, each with a different focus.

- foursquare venue API
- google places API v3
- ESRI geocoder
- openstreetmap features
- mapzen poipond

### Foursquare

https://developer.foursquare.com/docs/categories

The foursquare taxonomy is extensive, it contains things like 'Country Dance Club', 'Palaces', 'Street Art', through to descriptions of one-off events like 'Music Festival'.

It's worth noting that their taxonomy is very closely linked to the concept of a 'checkin', for instance they have a large list of definitions for academic buildings such as 'College Tennis Court' and hundreds of tags for varieties of cuisines such as 'Scandinavian Restaurants'.

The top level of their data taxonomy is:

```
'Arts & Entertainment',
'College & University',
'Event',
'Food',
'Nightlife Spot',
'Outdoors & Recreation',
'Professional & Other Places',
'Residence',
'Shop & Service',
'Travel & Transport'
```

Interestingly they have a whole top-level section for 'College & University', one for 'Event' and have grouped 'Hotels', 'Airports' and 'Bus Stop' under 'Travel & Transport'.

The 'Shop & Service' section is very thorough, some of the sub-sections such as 'Clothing Store' contain further sub-sections such as 'Kids Store' (childrens apparel)

Something you diehard foursquare users may notice is the tag 'Moving Target' which is used for trains and things which don't have a fixed lat/lon; this is again due to users performing a 'checkin'.

Each venue must contain one or more categories from this list.

### Google places API

https://developers.google.com/places/supported_types

The google taxonomy is much smaller than foursquare and it is much more focussed on result filtering than in-depth categorization.

It's pretty straight forward but includes some unusual entries such as 'rv_park' which I wouldn't have expected to find in a list of <100 categories.

They seem to have made an attempt to drill-down further in some areas than others, eg 'hindu_temple' and 'beauty_salon' represent an attempt at better categorizing both religion and retail but confusingly they chose not to thougoughly cover those areas. ie. they have 'synagogue', 'church' and 'mosque' but not all religions are represented here, it's not clear why.

In 'table2' they have what appears to be internal tags, which they say you cannot explicitely target using the 'types' filter.

This may be telling of how they categorize their data internally, it might be a good idea for us to explore this option too; rather than the existing 'layer==dataset' approach we have for admin areas.

### ESRI geocoder

https://developers.arcgis.com/rest/geocode/api-reference/geocoding-category-filtering.htm#ESRI_SECTION1_502B3FE2028145D7B189C25B1A00E17B

The ESRI taxonomy is simple and yet drills down within categories like 'Food' sufficiently enough to provide domain specific geocoding possible.

The top level of their data taxonomy describes the type of data:

```
'Address',
'Postal',
'Coordinate System',
'Populated Place',
'POI'
```

The second-level taxonomy for the 'POI' category is:

```
'Arts and Entertainment',
'Education',
'Food',
'Land Features',
'Nightlife Spot',
'Parks and Outdoors',
'Professional and Other Places',
'Residence',
'Shops and Service',
'Travel and Transport',
'Water Features',
```

Interestingly, they provide categories for geological features in the 'Land Features' and 'Water Features' categories.

The 'Food' category has a nice coverage of most common eating venues.

### Openstreetmap

http://wiki.openstreetmap.org/wiki/Map_Features

OSM contains a multitude of tags, some of which are documented in the wiki above.

Due to the nature of OSM, lots of the tags are for defining geographic features and not nessesarily describing the function of places. However there are a bunch of tags which are useful in this regard such as 'amenity:hospital', 'emergency:ambulance_station' and 'building:farm'.

These tags will be the best+largest source of granular information about places and so our taxonomy either needs to match 1:1 or easily map from OSM tags to our own.

It's also important to note that anything which does not contain a 'name' tag is not going to be searchable. eg. items marked as 'amenity:bicycle_rental' with no 'name' cannot be imported.

One of the areas which OSM has covered particularly well is transport hubs, eg. they have seperate tags for 'dock' and 'boatyard' and go as far as to seperate out things like 'railway:subway', 'railway:monorail', 'railway:tram' and 'railway:funicular'.

### POI Pond

https://github.com/mapzen/poipond/blob/c3eb284ca18efbcbd5917b718e3114209c2e31d9/db/seeds.rb

Mapzen has an existing POI classification project which contains a mapping between OSM tags and a simplified taxonomy.

The top-level categories are 7 top level categories including 'Other', the most detailed categories are 'Restaurants' and 'Shopping':

```
'Restaurants',
'Nightlife',
'Shopping',
'Services',
'Transportation',
'Entertainment',
'Other'
```

## Design considerations

### Aim for a small but useful taxonomy

It seems best to start with a minimum viable taxonomy and work to expand it as we learn more about how it's used.

It appears that the google taxonomy started small and then expanded to ~100 tags before they stopped adding new tags, this may be in order to avoid deprecation, renaming etc.

### Avoid deprecation

The taxonomy should be considered a public API and so therefore deprecation should be avoided where possible. eg. if we support the tag `recreation:yoga` and then later deprecate the tag it may have adverse affects on consumers who rely on that functionality.

## Pelias taxonomy v1 proposal

### Top Level

- `accommodation` - hotels / other non-residential places to sleep
- `admin` - political/state/regional administrative boundaries.
- `entertainment` - personal enjoyment, fun, all ages
- `education` - primary focus is education/training/study
- `finance` - primary focus is money/currency/investment
- `food` - eating & drinking, from fine-dining to food trucks & supermarkets
- `government` - govt buildings including all branches of national and foreign govts. includes fire/police/embassy/courthouse buildings & military installations
- `health` - physical/mental health & pharmaseutical professionals including both retail and services. does not include general wellbeing or spirituality. does not include animals
- `industry` - primary focus is processing of raw materials, manufacture of goods in factories.
- `natural` - geological features such as rivers, lakes, mountains etc.
- `nightlife` - places where adults go to socialize and relax in the evening. do not use for places which primarily cater to young people
- `recreation` - sports, gyms, parks and the outdoors, wellbeing
- `religion` - places of worship (all forms), ceremonial sites, spirituality
- `professional` - primarily sells services
- `retail` - primarily sells products
- `transport` - primarily responsible for the movement of people, public/private

### Transport - second & third level

In order to create geocoders focussed specifically on travel, routing and public transport it is nessesary to provide a more granular taxonomy for the `transport` category.

- `transport:road`
- `transport:road:taxi`
- `transport:road:bus`
- `transport:road:coach`
- `transport:rail`
- `transport:rail:subway`
- `transport:rail:train`
- `transport:rail:tram`
- `transport:sea`
- `transport:sea:ferry`
- `transport:air`
- `transport:air:airport`