# Categories Filter

We need to add the ability to search for records in specific categories.
Categories need to be mapped from original data sources into a common taxonomy.

## Proposed Features

### `/search`

##### Functionality
- Add new filter parameter called `categories`
- User should be able to specify this filter along with `text` as well as without `text`
- The filter should accept either a single value or a comma separated list of values
- When multiple values are provided, the filter should be an **OR** and records with any one of the values should be returned

#### Questions ???
- Does it make sense to allow queries with `categories` filter, but no `text` or `focus`? What do those results represent? It seems like we should enforce either `text` or `focus` be present when using the `categories` filter. Without either of these, the number of hits would also be too great and could have significant performance implications.

##### Validation
Here are examples and possible acceptance tests to validate this feature:

- `/v1/search?categories=food&text=Didi` -> `1)	DiDi Dumpling, Manhattan, New York, NY, USA`
- `/v1/search?categories=health&focus.point.lon=-73.984537&focus.point.lat=40.740134`
- `/v1/search?categories=food&text=Didi&focus.point.lon=-73.984537&focus.point.lat=40.740134`

