After all work is QAed and merged to the `main` branch, cut a release on the main branch by:

1. Checking out the main branch (on the `wri/wri_sites` repo):

```
git clone git@github.com:wri/wri_sites.git
cd wri_sites
git checkout main
git pull
```
2. Determine the tag number. If this is a **Flagship** deploy, aka a new release, increment the second number: 10.**5**.0. If this is an IO deployment, or a release to fix bugs in the last deployment, increment the third number: 10.5.**1**
2. Adding a tag (create one higher than the highest at https://github.com/wri/wri_sites/tags):

```
git tag -a "9.0.X" -m "Release 9.0.X - bug fixes, etc"
git push --tags
```

3. Make sure the release tag shows up at https://github.com/wri/wri_sites/tags

4. (Optional) Crafting a release from the tag by visiting https://github.com/wri/wri_sites/releases/new and finding the tag you just created.

Upstream repos can now pull down the latest release by running `composer require wri/wri_sites`. It may take up to 10 minutes for packagist to see the new release.