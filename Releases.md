Generally, releases are noted with tags. Per [#79](https://github.com/jonm/SillyMUD/issues/79), we will be using [semantic versioning](http://semver.org/) for our release versioning scheme.

Rules of the road:
* Tags should be named `v<major>.<minor>.<patch>`, as in [v0.1.9](https://github.com/jonm/SillyMUD/tree/v0.1.9).
* Make sure you are tagging a commit on master that has a passing CI build!

For easy reference, this can be done as follows, for example:

```
$ git tag -a v0.1.10 -m "Release tag 0.1.10"
$ git push origin v0.1.10
```

You can fetch tags locally with `git fetch --tags`.