## Branches
- `main`: Production code that is live [here](https://mampf.mathi.uni-heidelberg.de). May only be ahead of `mampf-next` by hotfix commits.
- `mampf-next` (idea: rename to `dev`): Latest development code. From here, continuous releases are merged into `main`. Staged environment available [here](https://mampf-dev.mathi.uni-heidelberg.de/).
- `experimental`: Experimental branch that is unstable. We force push to it to set its HEAD to commits we like to test. The respective staged environment is available [here](https://mampf-experimental.mathi.uni-heidelberg.de/). To force push to any commit, checkout any other branch, find the relevant commit id, then do `git branch -f experimental <commit-id>`, followed by `git push -f origin experimental`.

Generally, we try to follow [this workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) closely, but _without_ a separate release branch. Furthermore, we try to incorporate [semantic versioning](https://semver.org/), although this is not a high priority as users always use the latest version, so breaking changes are not a problem per se.

<img alt="Git branches workflow" src="https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=1263" width="600px"/>


## Webhooks
Upon pushing to `main`, `mampf-next` or `experimental`, a webhook is sent out to the Mathi server where the redeploy script for the respective environment is started. The logs can be viewed in real-time in [Dozzle](https://dozzle.mampfer.mathi.uni-heidelberg.de/).


## CI/CD

TODO