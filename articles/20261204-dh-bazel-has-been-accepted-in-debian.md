---
title: "dh-bazel has been accepted into the Debian archive"
emoji: "🪔"
type: "tech"
topics: ["Debian"]
published: false
---

# dh-bazel has been accepted into the Debian archive

## Introduction

`dh-bazel`, a debhelper buildsystem for packaging software that uses Bazel, has been accepted into the Debian archive. Version 0.10.1 is now available in Debian unstable.

With `dh-bazel` now available in unstable, I can update Mozc's Debian packaging to use it for the Bazel build.

I have been developing `dh-bazel` for several months as part of my effort to package newer versions of Mozc with Bazel. The project has gone through several iterations since the initial prototype. Before the first upload, I asked the Debian Bazel community for feedback on the mailing list; see the [November 2026 archive](https://lists.debian.org/debian-bazel/2026/11/threads.html). I wrote about the early work and later improvements in these posts:

[https://kenhys.hatenablog.jp/entry/2026/09/17/215331:title]

[https://kenhys.hatenablog.jp/entry/2026/09/19/173344:title]

## What dh-bazel does

Debian package builds commonly use debhelper commands. `dh-bazel` adds Bazel support to that workflow, allowing `dh_auto_build` to run Bazel during a package build.

The package rules do not need to invoke `bazel` directly. They use the standard `dh_auto_build` interface, and `dh-bazel` takes care of running Bazel as part of the debhelper workflow.

Bazel projects declare external dependencies as modules, which are usually fetched from the Bazel Central Registry (BCR). For Debian packaging, `dh-bazel` can redirect these dependencies to modules packaged by Debian or to adapters bundled with `dh-bazel`. An adapter tells Bazel to use a Debian system library for a dependency. This helps build packages without downloading those dependencies from the BCR.

For example, add the following to `debian/rules` to select the Bazel buildsystem and build a target:

```makefile
#!/usr/bin/make -f

%:
	dh $@ --buildsystem=bazel

override_dh_auto_build:
	dh_auto_build -- //:hello
```

`//:hello` is an example Bazel target label; replace it with a target from the project being packaged. `dh-bazel` provides a common interface for this integration, so each Debian package does not need to implement the same build logic from scratch.

## Limitations

`dh-bazel` cannot resolve every Bazel dependency automatically. It detects modules installed by Debian packages and bundled adapters that include a `MODULE.bazel` file. but it is not good enough.

For these cases, package maintainers may need to configure `DH_BAZEL_OVERRIDE_MODULES` to select an adapter, or `DH_BAZEL_PKGCONF_MODULES` to resolve a module to Debian system libraries through pkgconf.

`dh-bazel` handles the build step, but does not install the resulting files into the Debian package. Maintainers must still list the build artifacts to install, for example in `debian/*.install`.

## Installing dh-bazel

Version 0.10.1 is available in Debian unstable. The package is maintained by the Debian Bazel Team, and its initial upload closed intent-to-package (ITP) bug #1154961.

On a Debian unstable system, install it with:

```sh
sudo apt install dh-bazel
```

See the [Debian Package Tracker](https://tracker.debian.org/pkg/dh-bazel) and the [Salsa repository](https://salsa.debian.org/bazel-team/dh-bazel) for package details and source code.

## Conclusion

Getting `dh-bazel` into the archive is a milestone in my effort to package Mozc with Bazel. I hope it will also help others packaging Bazel-based software for Debian.

However, I have realized that demand for `dh-bazel` is still limited, so I will move it into maintenance mode. I will continue developing features needed for Mozc packaging; outside that work, I will focus on bug fixes and necessary updates.
