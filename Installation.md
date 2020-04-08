Once all the basic features are in, I'll start making GitHub releases with precompiled executables and packages. For now, you can either compile from source or download a CI build.

## Installing a package
GitLab CI builds binaries: https://mau.dev/tulir/gomuks/pipelines

// TODO: make it build debian packages as well ([#137](https://github.com/tulir/gomuks/issues/137))

There's also a nixpkg maintained by [@tilpner](https://github.com/tilpner): [gomuks](https://github.com/NixOS/nixpkgs/blob/master/pkgs/applications/networking/instant-messengers/gomuks/default.nix)

## Compiling from source
0. Install [Go](https://golang.org/) 1.12 or higher
1. Clone the repo: `git clone https://github.com/tulir/gomuks.git && cd gomuks`
2. Build: `go build`

Simply pull changes (`git pull`) and run `go build` again to update.

## Debugging
If something doesn't work but it doesn't crash, check the `/tmp/gomuks/debug.log` file for any errors.