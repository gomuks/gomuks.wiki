Once all the basic features are in, I'll start making GitHub releases with precompiled executables and packages. For now, you can either compile from source or download a CI build.

## Installing a package
GitLab CI builds binaries: https://mau.dev/tulir/gomuks/pipelines

// TODO: make it build debian packages as well ([#137](https://github.com/tulir/gomuks/issues/137))

There's also a nixpkg maintained by [@tilpner](https://github.com/tilpner): [gomuks](https://github.com/NixOS/nixpkgs/blob/master/pkgs/applications/networking/instant-messengers/gomuks/default.nix)

## Compiling from source
### 3rd Party-Dependencies
* limolm-dev
* [Go](https://golang.org/) 1.13 or higher
### Build-Steps
1. Clone the repo: `git clone https://github.com/tulir/gomuks.git && cd gomuks`
2. Build: `go build`

Simply pull changes (`git pull`) and run `go build` again to update.