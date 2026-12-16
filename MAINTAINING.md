This fork publishes iPad and iPhone builds of morerokk/MHGURecomp. Its iOS changes live on the branch ios.

The release job is .github/workflows/fork-release.yml ("iOS release" in the Actions tab). Every hour it checks whether morerokk/MHGURecomp has a release newer than this fork's latest. If so, it merges that tag into ios, translates the game code, builds the IPA on GitHub's macOS runner and publishes MHGURecomp-iOS.<tag>.<revision>.ipa as a release. Run it by hand (Run workflow) with revision 2, 3 and so on for a fork-only update of the same upstream release, or with publish off to build only.

Secrets it needs.

- ASSETS_DEPLOY_KEY, a read-only deploy key for the private repository cerroverb/mhgu-private-assets, which holds the game's own executable files (main, sdk) that the build needs. They come from the user's own copy of the game and are never published. A new maintainer needs a private repository of their own with files from their own copy, a deploy key for it, and that repository's name in the workflow.
- The job's own GITHUB_TOKEN pushes the merge and publishes the release. GitHub refuses that push when the merge changes a file in .github/workflows, so in that case push the merge by hand with a token that has the workflow scope.

Merging a conflict by hand. When the job fails with "Merge conflict", clone this repository, check out the release branch named above, run `git fetch https://github.com/morerokk/MHGURecomp.git --tags`, then `git merge <the new upstream tag>`. Resolve the files git lists, keeping both upstream's changes and this fork's platform changes, commit, push the branch, and start the workflow again from the Actions tab (Run workflow). The job sees the tag is already merged and goes on to build and publish.

The optional secret CLAUDE_CODE_OAUTH_TOKEN lets the job try that merge, and one repair of a failed build, automatically with Claude Code. It is not needed. Without it the run simply fails on a conflict and waits for the merge by hand described above.

Switching the job off. `gh workflow disable fork-release.yml -R cerroverb/MHGURecomp-iOS` stops it, and `gh workflow enable` starts it again. Delete the secrets with `gh secret delete NAME -R cerroverb/MHGURecomp-iOS` if the job is retired for good.

Maintainers wanted. If you would like to take this fork over, open an issue here.
