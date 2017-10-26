# Setup

1. Generate Github access token with `public_repo` scope: [Instructions](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/)
1. Go to Travis settings for project: https://travis-ci.org/hyperh/heyseli/settings
    1. Set the environment variable `GITHUB_TOKEN` to the access token generated in Step 1
    1. Build branch updates: `On`
    1. Build pull request updates: `Off`

# Deploy

1. Commit a change to `master` branch
1. Travis will notice this and start the build and deployment process 

# Tips

## `fatal: Couldn't find remote ref refs/pull/649/merge`

If `Build pull request updates: On`, then you can't close the PR otherwise you will get the above error.

https://github.com/travis-ci/travis-ci/issues/5693