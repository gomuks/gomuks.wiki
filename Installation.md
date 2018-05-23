Once all the basic features are in, I'll start making GitHub releases with
precompiled executables and packages.
For now, you can either compile from source or download a CI build.

## Installing a package
There's a CI build system that outputs binaries and debian packages to [dl.maunium.net/programs/gomuks](https://dl.maunium.net/programs/gomuks). If you install the debian package, the binary can be found in `/usr/bin/gomuks`.

There's also a nixpkg maintained by [@tilpner](https://github.com/tilpner): [gomuks](https://github.com/NixOS/nixpkgs/blob/master/pkgs/applications/networking/instant-messengers/gomuks/default.nix)

## Compiling from source
0. Install [Go](https://golang.org/) 1.10 or higher
1. Run `go get -u maunium.net/go/gomuks`
2. gomuks should now be in `$GOPATH/bin/gomuks`
