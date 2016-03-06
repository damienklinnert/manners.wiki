OSX: Simply run stack build. Then to reduce the size, copy the executables from the `.stack-work` folder and run the following operations on them.

    $ tar -cf manners-0.2.0.0-x86_64-linux.tar manners-0.2.0.0-x86_64-linux
    $ gzip manners-0.2.0.0-x86_64-linux.tar 

The resulting binary should be much smaller. Simply upload the originals and `.tar.gz` files now.

*To build the linux executable on OSX via docker, check the branch [linuxbuild](https://github.com/mannersio/manners/tree/linuxbuild) (stack.yaml, manners.cabal)*

## Checklist

- [ ] update manners.cabal version
- [ ] update version in manners executable
- [ ] update changelog
- [ ] git tag with the version