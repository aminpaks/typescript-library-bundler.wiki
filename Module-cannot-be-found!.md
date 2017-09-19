### Node modules symlinks issue
Apparently there's an issue with rollup that cannot find symlink directories inside of `node_modules` folder. This causes an error that bundler cannot find some of modules that are used in the library.

A temporarily fix would be simply remove the symlinks and install them by npm properly.