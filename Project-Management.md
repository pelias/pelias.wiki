# General Project Management Overview
TKTK

## Using Sprinter to manage Github Milestones
Creating Github Milestones across _all_ of our repositories can be a tremendous pain. Even if Waffle lets us manage our dozens of repositories, it doesn't let us easily unify our labels and milestones.

[Sprinter.js](https://github.com/rhyolight/sprinter.js) helps manage milestones across multiple repositories. It lets you create, modify, view, and delete milestones across repositories.

To work with it, `npm install -g sprinter`.

### Example sprinter config statement
```
REQUIREMENTS
Environment variables with the GitHub username and personal access token (NOT your master password) for API calls:
    GH_USERNAME=<username>
    GH_PASSWORD=<personal access token>
Create a personal access token for sprinter.js at https://github.com/settings/applications -> 'Generate token' with 'repo', 'public_repo', and 'repo:status' checked.

USAGE
    sprinter <command> <cmd-options> --repos=org/repo,org2/repo2
 or
    sprinter <command> <cmd-options> --repos=./path/to/repo/file
```

In our case: `sprinter createLabels feedback --repos=repos.txt`

### List of repositories we currently work with:
Please add to this as needed:

```
pelias/pelias
pelias/pelias-android-sdk
pelias/geonames
pelias/deprecated-quattroshapes
pelias/openstreetmap
pelias/esclient
pelias/dash
pelias/schema
pelias/config
pelias/mergeable
pelias/suggester-pipeline
pelias/quattroshapes
pelias/prop-stream
pelias/api
pelias/abbreviations-gatherer
pelias/addresses
pelias/demo
pelias/line-interpolate-points
pelias/posterity
pelias/dbclient
pelias/regression-tests
pelias/vagrant
pelias/quattroshapes-patch
pelias/schema-mapper
pelias/model
pelias/presentation
pelias/openaddresses
pelias/address-deduplicator
pelias/tiger
pelias/polygon-lookup
pelias/pbf-parser-comparison
pelias/pbf2json
pelias/ownership
pelias/init
pelias/fences-builder
pelias/admin-lookup
pelias/logger
pelias/acceptance-tests
pelias/feedback
pelias/pelias-dashboard
pelias/fences-slicer
pelias/chef-osmpolygons
pelias/cli
pelias/fences-cli
pelias/osm-featurelist-evaluation
pelias/playground
pelias/pelias-doc
pelias/compare
pelias/geocoder-test
pelias/osm-geocoding-tester
pelias/fuzzy-tests
pelias/fuzzy-tester
pelias/geocodejson-spec
pelias/query
pelias/locmux
pelias/whosonfirst
pelias/leaflet-geocoder
pelias/wof-admin-lookup
pelias/wof-regioncode-lookup
pelias/wof-countrycode-lookup
pelias/parallel-stream
mapzen/leaflet-geocoder
pelias/wof-pip-service
```