Travis builds can be debugged locally by `ssh`ing into them.
The `travis` package comes with a convenience function `travis_debug_job()` which only needs the Job ID of the respective Travis build:

```r
travis::travis_debug_job(<jobid>)`
```

The Job ID can be found in the first lines of each Travis build.

Afterwards, wait until the debug build shows a `ssh <key>` line. You can use this to `ssh` into the build and debug it locally.

By default debug mode is not enabled for public Travis repos but I enabled it for RQGIS.

More information: https://docs.travis-ci.com/user/running-build-in-debug-mode/