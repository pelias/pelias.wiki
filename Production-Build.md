## the easier way...

#### step 1
Make yourself a github token, like so

![screenshot](images/github_api_access_token.png)

#### step 2
Clone and install [repo-crawler](https://github.com/dianashk/repo-crawler)

```bash
$ git clone git@github.com:dianashk/repo-crawler.git
$ cd repo-crawler
```

#### step 3
Run repo-crawler merge utility

```bash
$ node merge.js <github-api-access-token> pelias
```

You should see output resembling the following, for every repo in the org that has a `production` branch.

```
[api] Good news: nothing to merge!
[scripts] Created PR: https://github.com/pelias/scripts/pull/13 with 4 commits [30 add / 22 del / 3 files]
[acceptance-tests] Existing PR found: https://github.com/pelias/acceptance-tests/pull/162
```

Using the above output you can hit each link to examine the pull requests and merge or close them as needed.

## the harder way

Look at each of the following repos to see which need merging and create pull requests where appropriate.

* [schema] https://github.com/pelias/schema/compare/production...master

* [api] https://github.com/pelias/api/compare/production...master

* [geonames] https://github.com/pelias/geonames/compare/production...master

* [quattroshapes] https://github.com/pelias/quattroshapes/compare/production...master

* [openstreetmap] https://github.com/pelias/openstreetmap/compare/production...master

* [openaddresses] https://github.com/pelias/openaddresses/compare/production...master

* [acceptance-tests] https://github.com/pelias/acceptance-tests/compare/production...master

* [scripts] https://github.com/pelias/scripts/compare/production...master