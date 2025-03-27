Process to release a new version:

- [ ] Merge everything you need into main.
- [ ] Ensure [this file in main](https://github.com/janie314/gnuplex/blob/main/backend/consts/consts.go) reports the correct version.
- [ ] Run:

```shell
git checkout main
git pull origin main
git tag "$(grep -Eo "[[:digit:]]+\.[[:digit:]]+" backend/consts/consts.go)"
git push --tags
git checkout release
git merge main
echo "Now fix merge your conflicts!"
```

- [ ] Fix your merge conflicts.
- [ ] Then run:

```shell
bundle
bundle exec rake build
git add .
git commit -m "Release $(grep -Eo '[[:digit:]]+\.[[:digit:]]+' backend/consts/consts.go) $(./backend/bin/gnuplex -source_hash)"
git push origin release
```

- [ ] Make sure [the release branch's CI](https://github.com/janie314/gnuplex/tree/release) passes