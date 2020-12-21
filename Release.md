1. Checkout an RC branch
```sh
git checkout -b rc/[***]
```

2. Update version and changelog
```sh
lerna version prerelease --conventional-commits --exact --no-git-tag-version --no-push
```
Changelog will be updated automatically, feel free to embellish it.

3. Propose a PR from the RC branch into the master branch.

4. Draft a release note in [Release](https://github.com/nervosnetwork/keypering/releases/new)

5. Merge the PR proposed above and the GitHub action will start. Once [Upload Artifacts to Release](https://github.com/nervosnetwork/keypering/actions?query=workflow%3A%22Upload+Artifacts+to+Release%22) finished, several assets should be appended into the release draft, then the Release is ready to publish, remember check **This is a pre-release** in the draft.