1. Make updates to the theme 
```bash
$ cd ~/.atom
$ atom -d
---
The theme is in /packages/demisx-light-syntax/ directory
```

1. Copy updated files to `~/atom-demisx-light-syntax/`
1. Commit updated version
```bash
$ git add .
$ git commit -m '[commit_message]'
```

Bump the version and publish updated theme on Atom repo and GitHub
```bash
$ apm publish minor # [major, minor, patch]
```