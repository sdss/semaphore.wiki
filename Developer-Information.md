Welcome to the semaphore wiki!


# Triggering a new release on PyPI

There is a GitHub Action (`publish.yml`) that will push new tagged releases to PyPI. This will only be run on tagged commits.

An example of how to trigger it:

```
git add some_file.py
git commit -m "descriptive changes"
git tag -a 0.2.7 -m "Tag change"
git push
git push --tags
```

This will push the new tagged release (0.2.7) to PyPI. 