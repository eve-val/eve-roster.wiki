# Pushing changes to prod

TODO: More here

## Git setup
```
git remote add staging dokku@pepperoni.of-sound-mind.com:roster-staging
```

```
git remote add prod dokku@pepperoni.of-sound-mind.com:roster
```

## Pushing

1. Sync the `master` branch
2. `git push staging` or `git push prod`
