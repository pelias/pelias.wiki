## dev :arrow_right: build :arrow_right: verify :arrow_right: deploy

![](images/pelias_deployment_flow.png)

:one: Develop locally, test using local setup and/or vagrant

:two: Submit PR (to `api`, `openstreetmap`, etc) and do the following:
 > Acceptance Tests: `env=DEV` `branch=feature_branch`

:three: Get team buy-in `+2` || :+1: :+1: || :ship: || :shipit: || `LGTM` || `GTG`

:four: Merge code and tests to `master` and deploy to __`DEV`__ environment.
 > Acceptance Tests: `env=DEV` `branch=master`

:five: Before the automated build on Thursday, merge all changes from `master` to `staging`.

:six: Automated build will index and deploy `staging` to __`PROD_BUILD`__ environment. Tests will run automatically after build succeeds.
 > Acceptance Tests: `env=PROD_BUILD` `branch=staging`

:seven: After automated build has completed and all tests pass, merge `staging` to `production`.

:eight: `PROD_BUILD` index can be promoted to `PROD` and latest code deployed.
> Acceptance Tests: `env=PROD` `branch=production`


## Updating Tests After a Build Fails

### Normal build (kicks off weekly + manually):
1. prodbuild creates a schema from staging branch, run all importers from staging branch, and when all the importers are done
2. Prodbuild runs acceptance test from staging branch
3. IF succeeds: cRreates a snapshot on S3 of all of Prodbuild's Elasticsearch index
4. Manual merge of all staging branches to production
5. Human runs Script to roll everything over, then the script finishes by deploying API

### If a test fails (because of a bad test) during a weekly build:

1. prodbuild creates a schema from staging branch, run all importers from staging branch, and when all the importers are done
2. Prodbuild runs acceptance test from staging branch
3. TEST FAILS - email goes out
4. Human investigates, updates tests (PR)
5. Test should be labeled - `buildfix`
6. Test gets merged to branch `master`, then to branch `staging`
7. From branch `staging`, rerun prodbuild, while disabling importing (there's a big config file that lets you do that)
8. Returns Step 3 (above - s3 snapshot)
