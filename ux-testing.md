UX Testing + Persona Development Plan
======================================

# Background
Pelias + Mapzen Search have attracted interest from a pretty large number of folks, both inside and outside the traditional geo space.

As part of our market research for Mapzen Search, we'd like to understand a bit more about our current and potential users. We'd like to know:
* Who they are (companies, groups, individuals) organized by segments (and better definitions of our segments)
* Why they'd be interested in a geocoder (whether they know it or not)
* What they're currently using (if anything)
* Essential data quality factors
* Pricing
* License issues
* Why they can't use it today
* Why they're not using it today
* What it would take for them to use it
* If they are using it, what made them switch
* What kind of result quality would be necessary to switch* What kind of data fields are necessary for thei ruse case
* What kinds of data features are useful for their use case (e.g. zip+4 postal codes in the US)

## This Document:
This document will outline our approach and general findings. Direct research will be grouped in a [shared folder (MAPZEN INTERNAL)](https://drive.google.com/drive/u/0/folders/0B0w4om8KqXUAZ0l6M0hBcW00NVE) in order to protect our users personal information. We'll frequently update this document (at least every three months) with our findings from ongoing research.

Here we'll outline the general approach we hope to take, our core market segments (with examples), questions we hope to ask users from each segment, potential market sizing, and expected findings for each (to state potential biases).

# Basic User Segmentation
This is a first stab at possible user groups. If this sounds like crazytalk, edit it and [email me](mailto:dr@mapzen.com).

* Commodity Batch Geocoding
* App Developer Looking For The Easiest Possible Way To Confirm Places / Autocomplete
* Market Research Company Looking to Join Datapoints together Based on Addresses
* Batch Geocoding, But Want to Run In Their Own Operation
* Custom Data / Proprietary data
* Didn't Know They Wanted a Geocoder, But it Sounds Like What They Need Now That They Know About It
* App Developer Looking For The Easiest Possible Way To Confirm Places
* App Reverser
* AdTech Reverser
* Political Data users
* Governments + Municipalities
* Delivery / Home Service Firms


## Autocomplete users


## Commodity Batch Geocoder
### Political Data Analysts
* ex
 * TurboVote
 * Political Campaigns
 * Advocacy groups
* Subsets
* Must Haves
 * Matching valid addresses; if its a valid address in the US, it needs to be the first result. And none others.
* Nice to Have
 * Address normalization; folks often use address normalization in the geocoder as their address normalization function, even if they don't need the location.
 * 5-box geocoding; key differentiator against consumer experience of Google Fusion Tables
 * Actionable political boundaries declared as search terms

### Marketing Data Analysts



## Reverse Geocoders
### App Reverser
Best personified by our Accelerator neighbors, Scarlet, these folks have lots of users and want to provide the weather to them when their users wake up every morning.
* ex.
 * Scarlet
 * Dark Sky
 * Foursquare
 * Yelp
* Subsets
* Must Haves
 * Great data; accurate and resonates with the person. Places should be human readable and “Yes I’m there”, minimal reformatting
 * Target-able to “region” e.g. neighborhood or an address depending on the circumstance
* Nice to Have
 * Awareness of relevance of data; smart defaults allow intelligent, and non-confusing overrides of what to display (and where to display it)



### AdTech Reverser
Nobody ever has just one question for a reverse geocoder. These folks have datsets, full of lots of datapoints, and they want to know what it, or where it is. Ususally they want it fast, so they can decide in real time whether to serve a particular ad to a particular person.
* ex.
 * ad brokers
 * Inventory managers
 * Publisher optimization
 * interactive exchanges  
* Subsets
* Must Haves
 * Blazingly high performance (ideally colocated)
 * Very high volume
 * Good coverage (global)
 * Possible to enrich with third party data at the api call
 * Batch good for analysis, streaming necessary for RTB
* Data:
 * Should be regional + segmented by area (e.g. down to neighborhoods, zip codes, FIPS codes, things that can be correlated to other consumer information).
 * More than about the point, they want to make decisions based on the (aligned) criteria of the responses




# Next Steps

We'll set up interviews with several folks across these areas.
## User Interviews
