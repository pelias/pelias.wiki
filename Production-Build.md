#### Step 1
Make yourself a github token, like so

![screenshot](images/github_api_access_token.png)

#### Step 2
Install [repo-crawler](https://github.com/dianashk/repo-crawler)

```bash
$ sudo npm install -g repo-crawler
```

#### Step 3
Run repo-crawler merge utility

```bash
# to merge master into staging
$ repo-crawler merge --auth [your-auth-token] --org pelias 
# to merge staging into production
$ repo-crawler merge --auth [your-auth-token] --org pelias --base production --head staging
```

#### Step 4
Run index rotation script.

This script completely automates the process of safely putting a new build and corresponding API code on production with no downtime.

```bash
cd ~/repos/mapzen/pelias-deploy #or wherever you've cloned https://github.com/mapzen/pelias-deploy
git stash # ignore any of your local config changes for this please
git pull # grab the latest changes
bundle install # just to make sure the dependencies are up to date
bundle exec rake -T # list all the tasks you can run if you are interested (optional)
bundle exec rake deploy:rotate_index prod # this will quickly start a task that runs on AWS. it takes an hour or so to complete