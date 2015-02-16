## Quality!?

Defining what are 'good' and 'bad' search results is very subjective; your opinion of what is 'relevant' may be very different from my own.

To make matters even more confusing; results for users located abroad may be different from your own; data coverage in your locality may be unpredictable; or just 'because geocoding' weird stuff happens..

In order to define some objective truths of quality we will first have to make certain assumptions about **who are our users?** and the **products they will build with it**.

## Our Users

**End Users** expect search to be intuitive and 'just work' as expected; first time, with no consideration of the development costs or underlying complexity.

**API Users** expect search to be reliable, scalable & configurable. They have a specific use case in mind and expect documentation to clearly explain how to achieve their desired results quickly.

**Developers** expect search to be configurable, reproducible and testable. When they see an existing quality issue, they want to fix it quickly and easily.

## Use Cases

### Global Gazetteer

Mapzen provides a consumer-oriented web application which allows an **End User** to query all available data.

We aim to provide an intuitive **End User** experience comparable to what you would get using existing web-based geographic search tools. 

As this is aimed at the **End User**, we must derive their intent almost exclusively from the single input string we are given to work with, using finely-tuned default settings.

- nominatim.openstreetmap.org
- maps.google.com
- here.com

### Coarse Geocoding

A common request from **API Users** is to only return results from certain administrative data layers.

In effect this returns only the names of cities, towns and neighbourhoods.

You can find this functionality all over the web, it powers the front page of all the top travel sites by providing an easy way for international organisations to quickly localise their **End Users**.

- airbnb.com
- tinder.com
- weather.com

#### reverse

Reverse coarse geocoding is extremely useful for Point-in-Polygon intersection.

An **API User** can quickly localise a list of users or place names in order to improve their own data taxonomy.

### Place Geocoding

Some applications only require Points-of-Interest information, this is increasingly popular among mobile apps and social networks.

An **End User** would expect to find a local eatery, train station or museum.

- foursquare.com
- instagram.com
- facebook.com

#### reverse

Reverse place geocoding is not particularly useful unless those places are also classified and categorised.

An **API User** or **End User** could very quickly find their 10 nearest cycle repair shops.

### Address Geocoding

An essential part of routing software and postal addressing; both the **API User** and the **End User** expect to be able to find any street address they input.

- uber.com
- amazon.com
- flowers.com

#### reverse

Reverse address geocoding is not very common but you can see it most obviously in taxi apps where they need to determine your street location using only hardware sensors.

## Quality Metrics

Perceived quality can be divided up in to a few different areas, listed from most objective through to most subjective.

### Consistency

How stable is this service, can I build on it now?

- is the system always available?
- were you previously able to find something which is now gone?
- is the overall quality improving or deteriorating?

### Coverage

How much of the world is covered and at what quality?

- are important local places not found in the index?
- do you find the administrative hierarchy wrong/confusing?
- is your street address missing from the results?

### Relevancy

How relevant are the results for you & your neighbour?

- are the results missing records you would expect to be there?
- are you finding foreign places that seem irrelevant?
- do you expect results to include foreign administrative areas?

### Intuition

How easy was it for an **End User** or an **API User** to find what they are looking for?

- is the autocomplete confusing things more than helping?
- do different queries seem to return results of varied quality?
- does it fail to understand your language or cultural nuances?

## Automated Testing

In order to measure relative quality improvements we need to set up a way of running automated tests inside a continuous delivery pipeline.

### Grouping Tests

We need to set up a way of linking individual tests to one or more issue/milestones so that we can measure velocity for that bug/feature over time.

### Brittle Tests

Test scripts should be able to handle some fluctuation in results. Tests which break on every release should be re-factored to allow some leniency.

### Reporting

Users need to be able to create reports to visualise the quality of each metric.

This is useful for **API Users** before deciding to adopt a specific service or to **Developers** before contributing their time.

Product owners should be able to quickly establish if a release had a positive or negative impact.

### Ease of Use

Testing tools should be as accessible as possible so that bugs are promptly reported and addressed. The tools should be simply enough for non-technical users to engage with regularly if need-be.
