# Categories Filter

We need to add the ability to search for records in specific categories.
Categories need to be mapped from original data sources into a common taxonomy.

## Proposed Functionality

### `/search` & `/autocomplete`

##### Functionality
- Add new filter parameter called `categories`
- The filter should accept either a single value or a comma separated list of values
- When multiple values are provided, the filter should be an **OR** and records with any one of the values should be returned

> :information_source: *User MUST provide `text` for the `/search` endpoint. To perform a categories search without `text`, the user should employ `/reverse`.*

##### Validation
Here are examples and possible acceptance tests to validate this feature.
Repeat all queries for `/autocomplete` as well.

Use of `categories` + `text`

`/v1/search?categories=food&text=Didi`

> DiDi Dumpling, Manhattan, New York, NY, USA


Use of `categories` + `text` + `focus`

`/v1/search?categories=food&text=Didi&focus.point.lon=-73.984537&focus.point.lat=40.740134`

> DiDi Dumpling, Manhattan, New York, NY, USA


Use of `categories` alone

`/v1/search?categories=food,health`

> error due to missing text param. inform user to switch to /reverse for such queries


### `/reverse`

##### Functionality
- Add new filter parameter called `categories`
- The filter should accept either a single value or a comma separated list of values
- When multiple values are provided, the filter should be an **OR** and records with any one of the values should be returned

##### Validation

Use of `categories` + `point`

`/v1/reverse?categories=health&point.lon=-73.984537&point.lat=40.740134`

> pharmacies near focus point



Use of `categories` list + `focus.point`

`/v1/reverse?categories=health,food&point.lon=-73.984537&point.lat=40.740134`

> pharmacies AND restaurants near focus point

 

## General Questions
- *Consider using `kind` instead of `categories` to match the vector-tiles and WOF terminology. To indicate that the parameter is a list, would we then use `kinds`? That sounds funny.*
- *Would it make more sense to add a new endpoint that allows for `categories` and `focus`. Possibly call it `/nearby`? Overloading `/reverse` doesn't feel very appropriate.*



