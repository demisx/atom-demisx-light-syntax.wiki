Make updates to the theme and commit changes
```bash
$ cd .atom/packages/demisx-light-syntax
$ git add .
$ git commit -m '[commit_message]'
$ git push origin
```

Bump the version and publish update theme on Atom repo
```bash
$ apm publish minor # [major, minor, patch]
```