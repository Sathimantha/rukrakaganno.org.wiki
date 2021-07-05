Welcome to the rukrakaganno.org wiki!

## Working with git

To update local files to the online repositoty
```
git pull
```

To commit local changes to online repository
```
git add .
git commit -m "commit description"
git push
```

To undo all local changes and revert to original git repository status
```
git stash -u
```

To check git status
```
git status
```


## For local preview
```
bundle exec jekyll serve --livereload
```