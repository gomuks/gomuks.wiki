Once all the basic features are in, I'll start making GitHub releases with precompiled executables and packages. For now, you can either compile from source or download a CI build.

## Installing a package
GitLab CI builds binaries: https://mau.dev/tulir/gomuks/pipelines

The dynamic binaries are built with e2ee support and depend on `libolm3`. The static binaries don't depend on anything (not even libc), but don't have e2ee support.

// TODO: make it build debian packages as well ([#137](https://github.com/tulir/gomuks/issues/137))

There's also a nixpkg maintained by [@tilpner](https://github.com/tilpner): [gomuks](https://github.com/NixOS/nixpkgs/blob/master/pkgs/applications/networking/instant-messengers/gomuks/default.nix)

## Compiling from source
0. Install [Go](https://golang.org/) 1.13 or higher.
   * If you want end-to-end encryption, also install `libolm-dev` and C/C++ compilers. Both libolm 2.x and 3.x work, but newer is of course recommended.
   * If you don't want encryption, disable CGO with `export CGO_ENABLED=0`.
1. Clone the repo: `git clone https://github.com/tulir/gomuks.git && cd gomuks`
2. Build: `go build`

Simply pull changes (`git pull`) and run `go build` again to update.