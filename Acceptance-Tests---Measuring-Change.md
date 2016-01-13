__NOTE: This page should probably be renamed to something more encompassing__

# Background
This page was created as part of the reinstantiation of acceptance testing as part of the Pelias build process for Mapzen Search after the public launch of Mapzen Search. 

The acceptance test suite is being revitalized after our long sprint to launch Mapzen Search with a large number of new tests and some additional functionality to make more visible changes in the system.

# Methodology For Creation of New Tests
Acceptance Tests should be thought of as the "Show Stoppers" or the DNFU tests. These are key places and test types that are extremely high profile, demoed in major markets and we can't afford to get wrong. While there will be a sizable number of these ~1k-3k they will be for major landmark POIs and administrative areas.

Fuzzy tests will be a broader set of tests (ideally in the ~3k-10k range) covering all aspects of the service, with a wide variety of categorized queries. Here, the purpose is not to understand the change of a particular top result, but to understand the *change in composition* of the results. Having a historical analysis of past versions of the test are important, as are categorizing each test and being able to track/chart changes for each category. (__note: yeah, that's new functionality, so for now we'll make the tests we want to see in the world and build the new functionality soon-ish__)

Focus in all of these should be a focus on **quality** over quantity. We should have multiple, very good tests, for each aspect of the service. And we have to be honest with ourselves when we have too many or the tests are malformed. Or when we're just disappointed that our code didn't work.

## First Pass:
### Acceptance Tests:
"_Popular_" places worldwide will be developed from the most trafficked pages on Wikipedia that have geotags. We'll find the top few thousand and cull the list from these. These will then be categorized into key kinds of searches (i.e. must this be the top result in search/autocomplete or merely in the top 5 result sets for a given query, should certain tests be used when looking at certain critical localities) and creating actual test queries covering all core areas of functionality. Emphasis here will be on creating a core set of "DNFU" queries that let us know if we have objectively "broken" something.

We need to have a collection of addresses that we should be able to reliably find, such as Mapzen office locations, for example. These can be built by hand or extracted from OSM and OpenAddresses in some automated fashion.

Tests that cover features such as layers and sources filters, as well as focus parameters should be created/updated.

### "Fuzzy" Tests
Fuzzy tests will also get their start from this set of Wikipedia drawn data.

For location targeting queries (focus.viewport/focus.point on search and point on autocomplete) we'll select 10 locations around the world to center these tests around. Tests will include a large amount of overlap between each of these sites as well as queries that would be expected to be vastly different between different places (testing things like local adminsitrative weighting, local POI search for brands) as well as largely the same (esoteric addresses).

We'll also draw tests from OpenAddresses & from the Official List of US Post Offices, which @stephenkhess attests are in sufficiently weird places.

### Categorization
We need to create a clear taxonomy for our tests. This should be used to track the kind of query (endpoint, parameter, parameters in combination), type of venue targeted by the query (for forward and reverse searches).

[*Note from @riordan*: I'd appreciate help in development of this taxonomy]

# Who's on the Hook?
Full-time project developers should run their tests locally and against a global build of the data. Project Technical Director [@dianashk](https://github.com/dianashk) & product manager [@riordan](https://github.com/riordan) are responsible for running these tests on any piece of code touching the service before *any* changes will be merged in. Their results of these tests will be a part of any pull request. This is not to say that PR's or builds not passing all tests will not be merged in, but that the circumstances and implications of a change must be fully understood by the team before any new code is accepted.

_A note on timing: if it's taking a while to get a PR tested, flag it to the team. Nag. The squeaky wheel gets the grease._

If you're an open source contributor looking to contribute code, reach out to a member of the team (either via our [Gitter Chat](https://gitter.im/pelias) or via [email](mailto:search@mapzen.com)) and we'll help you get set up. If this clause is still here, there's a good chance we haven't created a separate helpfile for "Getting Started with Testing" because we're just getting this process off the ground. Please reach out, and it'll likely help us even more folks out.

To answer the question posed by this section header: all of us.


# Updating Tests After a Build Fails
Normal build (kicks off weekly + manually):
1. prodbuild creates a schema from staging branch, run all importers from staging branch, and when all the importers are done
2. Prodbuild runs acceptance test from staging branch
3. IF succeeds: cRreates a snapshot on S3 of all of Prodbuild's Elasticsearch index
4. Manual merge of all staging branches to production
5. Human runs Script to roll everything over, then the script finishes by deploying API

If a test fails (because of a bad test) during a weekly build:
1. prodbuild creates a schema from staging branch, run all importers from staging branch, and when all the importers are done
2. Prodbuild runs acceptance test from staging branch
3. TEST FAILS - email goes out
4. Human investigates, updates tests (PR)
5. Test should be labeled - `buildfix`
6. Test gets merged to branch `master`, then to branch `staging`
7. From branch `staging`, rerun prodbuild, while disabling importing (there's a big config file that lets you do that)
8. Returns Step 3 (above - s3 snapshot)
