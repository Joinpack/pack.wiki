These instructions follow the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

1. **Choose a descriptive branch name.** It should be lowercase and hyphen-separated, such as `fuzzy-rules`. Also, it shouldn't start with `hotfix` or `release`.
2. **Before coding anything, create a new branch with this name, starting from 'develop'**. I.e., run:
  ```bash
  git fetch origin
  git checkout develop
  git merge origin/develop
  git checkout -b your-branch-name
  ```
3. **Make commit(s) to your feature branch.** Each commit should be self-contained and have a descriptive commit message that helps other developers understand why the changes were made. For how to write really good commit messages see the [guide from the Linux project](https://github.com/torvalds/subsurface-for-dirk/blob/a48494d2fbed58c751e9b7e8fbff88582f9b2d02/README#L88-L115) (Note that we do not sign off commits in Pack). However, do not write "Fix #ISSUE_NUMBER" (e.g. Fix #99999) in your commit messages, as this will cause Github to close the original issue automatically. You can rename your commit messages using `git commit --amend`.
  - Before making the commit, do some sanity-checks:
    - Start up a local instance of Pack and do some manual testing in order to check that you haven't broken anything!
    - Ensure that your code follows the style rules and that it is well-tested.
    - Ensure that the code has no lint errors by running eslint: `./node_modules/.bin/eslint src/*`
    - Use a tool like `git diff` or `meld` to check that the changes you've made are exactly what you want them to be, and that you haven't left in anything spurious. Make sure to do this before you push.
  - To actually make the commit and push it to your GitHub fork, run:
    ``` bash
    git commit -a -m "{{YOUR COMMIT MESSAGE HERE}}"
    git push origin {{YOUR BRANCH NAME}}
    ```
    Make sure to do this from the command line (and not GitHub's Desktop client), since this also runs some important presubmit checks before your code gets uploaded to GitHub. If any of these checks fail, the push will be interrupted. If this happens, fix the issues that the tests tell you about and repeat the instructions above ('commit' and then 'push').
4. **When your feature is ready to merge, create a pull request.**
  - Go to the repository on GitHub, select your branch from the dropdown menu, and click "pull request". Ensure that the 'base' branch is 'develop'. Add a descriptive title explaining the purpose of the PR (e.g. "Fix issue #bugnum: add a warning when the user leaves a page in the middle of an exploration.").
    - If the PR resolves an issue on the issue tracker, the title must start with **"Fix #bugnum: "**. This will be the case for most PRs.
    - However, if your PR fixes part of a bigger issue (e.g. the first-contributor-issues listed above), please use **"Fix part of #bugnum: "** instead. Otherwise, GitHub will close the entire issue automatically when your PR is merged.
  - Fill out the PR checklist, ensuring that your PR description includes the issue number (e.g. "This PR fixes issue #bugnum" or "This PR fixes part of issue #bugnum").
  - Click "Create pull request", then immediately check the "Files changed" tab on your PR on GitHub and read it carefully to make sure that the changes are correct (e.g., that you haven't left out important files that should be part of the PR. (If not, please fix this by making additional commits, or by closing this PR and submitting a new one, before requesting a review.) This is a good way to catch obvious errors that would otherwise lead to delays in the review process.
  - Request a review from the issue's "owner" (which can be found in a label on the issue) and also set them as the PR assignee.
  - Leave a top-level comment on your PR saying "@{{reviewer}} PTAL", where {{reviewer}} is the GitHub username of your reviewer. ("PTAL" means "Please take a look".)
  - After a while, check your PR to see whether the automated checks have passed. 
  - Then, wait for your code to get reviewed! While you're doing so, it's totally fine to start work on a new PR if you like. Just make sure to checkout the develop branch and sync to HEAD before you check out a new branch, so that each of your feature branches is based off the main trunk.





## Credits
Some of these were based on (and shamelessly copied from) the [Oppia style guide](https://github.com/oppia/oppia/wiki/Coding-style-guide)