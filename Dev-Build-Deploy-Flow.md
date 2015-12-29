## dev :arrow_right: build :arrow_right: verify :arrow_right: deploy

![](images/pelias_deployment_flow.png)

:one: Develop locally, test using local setup and/or vagrant

:two: Submit PR (to `api`, `openstreetmap`, etc) and do the following:
 > Acceptance Tests: `env=DEV` `branch=feature_branch`

:three: Get team buy-in `(+2)` || `(+1) + (+1)` || :ship: || :shipit: || `LGTM` || `GTG`

:four: Merge code and tests to `master` and deploy to __`DEV`__ environment.
 > Acceptance Tests: `env=DEV` `branch=master`

:five: Before the automated build on Thursday, merge all changes from `master` to `staging`.

:six: Automated build will index and deploy `staging` to __`PROD_BUILD`__ environment. Tests will run automatically after build succeeds.
 > Acceptance Tests: `env=PROD_BUILD` `branch=staging`

:seven: After automated build has completed and all tests pass, merge `staging` to `production`.

:eight: `PROD_BUILD` index can be promoted to `PROD` and latest code deployed.
> Acceptance Tests: `env=PROD` `branch=production`