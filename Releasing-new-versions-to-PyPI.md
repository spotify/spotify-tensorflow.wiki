1. Make sure you have the appropriate credentials in your ~/.pypirc.
2. Update and tag release
```
    git commit --allow-empty -m "Release v?.?.?"
    git tag ?.?.?
    git push --tags origin master
```

3. Double check that [CircleCI](https://circleci.com/gh/spotify/spotify-tensorflow/tree/master) build is happy
4. Release to PyPI
```
python setup.py sdist upload -r pypi
```