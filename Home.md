Welcome to the manners wiki!


## Cutting Release Versions

OSX: Simply run stack build. The resulting executable is quite large. To reduce the size, two commands should be run:

    $ strip -SXx manners
    $ gzexe manners

The resulting binary should be much smaller.

*To build the linux executable on OSX via docker, check the branch `linuxbuild`*