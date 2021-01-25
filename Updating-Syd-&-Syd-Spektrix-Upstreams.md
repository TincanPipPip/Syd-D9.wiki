## Setup
- Setup this repo as a blank local D9 site
- Ensure local dev files [aren't tracked](https://github.com/TincanPipPip/Syd-Upstream/wiki/D9-Local-development)
** TODO **
- Add a remote to the Spektrix Upstream repo:
```
git checkout spektrix
git remote add spektrix git@github.com:TincanPipPip/Syd-Upstream-Spektrix.git
```

## Notes
- There are 2 branches: `master` and `spektrix`. Syd Spektrix is run from a separate repo, so all changes must be pushed both to this repo and the Syd Spektrix repo

## Making updates
- Thoroughly test all changes locally
- When satisfied, export config/compile theme
- Update `CHANGELOG.md` outlining all changes
- Push changes to master
- Update Spektrix branch:
```
git checkout spektrix
git merge master
git push
git push spektrix spektrix:master
```