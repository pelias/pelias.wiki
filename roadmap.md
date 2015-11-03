Mapzen Search / Pelias Roadmap
===============================
Short-to-Mid-term
---------------------

# Background
This document outlines the focus of the Mapzen Search / Pelias Geocoder team over the next several months. Particular focus is on the next two months (late October 2015 through December 2015)

## What This Document Doesn't Cover:
* Promises of timelines
* Difficulty of implementations
* What's Happening (Tactically) After January, 2016
* The Meaning of Life

## What the Document Does Cover:
* Theory of Pelias/Mapzen Search (attempting to restate the raison d'être)
* Short-term Outline of Project Work
* Medium-term framing of features & focuses
* Setting up long-term product discovery

## The Goals of This Product
Produce a world-class global geocoder for consumer + enterprise. Big whoop. Most global geocoders go from OK (where the algorithms work) to good by buying their data and buying more when there are gaps. We don't get to do that. That data we get to know, everyone else gets to know as well.

Instead of buying it, we have to make the most use and sense of every piece of data in our system. We've got to be thriftier and craftier with it. We can't just drive streets to get addresses; we've got to make inferences where we can and shine a light where that data's got to be improved.

We've got to build a system folks can contribute to and improve worldwide. This means improvement of the data, making it visible where to improve that data (targeted for each class of our users), making it easy to improve the data (targeed for each class of our users), making it visible how our logic and interpretation works, and making it easy for any user to improve our logic and interpretation of the data (targeted toward each class of our users).

It's not enough to be an open source geocoder. There are plenty of those. Pelias is the geocoding framework. It should be designed to make the most of any dataset available to it. It should be designed to improve based on user-contributed insights. It should be able to scale, but also be customized. And Mapzen Search is the flagship, the service that serves 90% of use cases for commodity geocoders today, but makes very visible where improvement is needed.

It's the only way we'll use this tool to grow the open data ecosystem. We can't be data snobs, turning away "imperfect" data or fixes that make significant improvements for large numbers of potential end-users (e.g. people geographically affected by a problem). We've got to go after the best open data we can and make the most of it. And then shine a light on where (geographically) improvements need to be made.

And we can't treat this like it's "just a search engine". It's more. There's a logic (really many logics) to the way the world is organized and it's our job to incorporate them so we're not just matching text, but making intelligent decisions. But we have the wind at our back. Our data's good and getting better. It's certainly global (and multilingual). And we've got some of the most interesting folks in the world interested in helping out. It's among the hardest problems in geo and will be incredibly hard work, but with a strong, global community like we have, it's hard to fail.

## Goals of this Release
* Improve global data as effectively as possible with the least effort
 * Import _[Who's on First](http://whosonfirst.mapzen.com)_ datasets to provide more comprehensive global coverage & integrate w/ Mapzen
 * Import [Transitland](https://transit.land) to integrate with Mapzen's core datasets
* Improve consistency of search results (through WoF + better balance of experience, particularly in autocomplete)
 * Use Who's on First as the basis for improving weightings in Autocomplete toward populated localities and regions
 * Abbreviations: Find places + addresses the way folks write and talk about them (e.g. `1600 Pennsylvania Ave, DC`, `6500 E 44th St, Tulsa, OK 74145` )

## Known Deficiencies
* Abbreviations - only work at country level, not yet live for states and cities [Who's on First is a building block to fixing this]
* Postal Codes - Really hard, deeply inconsistent. Can make some progress from POImatching on addresses out of OSM + OpenAddresses, but doesn't let us really offer postal code search with any comprehensiveness
* Query Consistency - When we determine a query is (definitively) an address, we should only be happy if we treat it as an address. The same is true of localities (a bit harder).
* Internationalization and Localization
 * We only import the "Primary name" for a place, so no "Eiffel Tower", only "Le Tour Eiffel"
 * Address parsing is a setback to the system; needs structure for addresses outside of US + Australia (see [OpenCage Addresses](https://github.com/OpenCageData/address-formatting) + [LibPostal](https://github.com/openvenues/libpostal))
  * Note: none of these are designed to parse partial addresses like you would see in autocomplete, so we need a methodology to detect these as well
* Illustrating gaps
 * Illustrating data gaps
 * Illustrating interpretation gaps
 * We absolutely need to find a way to elevate to our potential users + the open data participants where there are gaps in data as well as gaps in interpretation of that data (e.g. address formatting, localization, translation)

## Who Comes Next
* Autocomplete
  * End Users
   * Them: Mapillary
   * Us: Erasermap
   * You: Use Erasermap Nightly
* Search
 * End Users
  * Meshu - location (address, named area) search
  * You: Erasermap Nightly
  * What 3 emoji
 * Batch Users
  * Faraday
  * Ontodia
* Reverse
 * End Users
  * [TK TK]
 * Business Users


# Short-Term Nitty-Gritty
## Who's on First
_Who's on First_ is a remarkably comprehensive global gazetteer. Where it is right now is great, but what's so important is the promise of the process that will go into improving it. Who's on First provides a robust framework for classifying our places, understanding the hierarchies (and multiple hierarchies) which contain a place, reasonable proxy data for making better judgements on how things should be weighted, placenames in multiple languages + colloquialisms.

It provides a lot of the data we're going to need to make smart judgements about weighting global results for "areas".

### Reverse Coarse Geocoding
Reverse Coarse Geocoding should be offered as a standalone component to the Pelias suite that enables point-in-polygon geocoding for Mapzen Search, a serious deficiency of the current offering. Peter + Diana are working on

## TransitLand


# The Next Next

## Analysis Engine

## "Searching" for POI's vs "Geocoding" for addresses
"Searching" for a place by name is structurally different from looking for an address. For one thing, the domains in which 

## "Query Consistency" (or: What to do about getting results "Right")
note: hetereogeneus and unambiguous
* If the city + the county are the same, all someone gives a crap about is the city and the county (e.g. fairfield, ct, Fairfield County, cT  )


# Definitions
For this document, we're going to try to stick to the definitions from the Who's on First terminology. But that eats up a lot of our favorite words. So here are some more.

Additionally:
* `Area` - non-venue/addressed `Place`. Neighborhood/campus and larger. These are general representations zones that enclose lots of other things.
