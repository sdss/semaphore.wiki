Welcome to the semaphore wiki!


# Triggering a new release on PyPI

There is a GitHub Action (`publish.yml`) that will push new tagged releases to PyPI. This will only be run on tagged commits.

An example of how to trigger it:

```bash
# Some functional changes
git add some_file.py

# Now update the version in setup.cfg and __init__.py
git add setup.cfg
git add python/sdss_semaphore/__init__.py

# Let's fucking rock
git commit -m "descriptive changes"
git tag -a 0.2.7 -m "Tag change"
git push
git push --tags
```

This will push the new tagged release (0.2.7) to PyPI, and a corresponding GitHub Action (`release.yml`) will create a new release on GitHub.

