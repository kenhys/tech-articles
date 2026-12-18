---
title: "Journey updating Mozc on Debian unstable from 2.29 to 3.35"
emoji: "🍥"
type: "tech"
topics: ["Debian", "Linux"]
published: false
---

## Introduction

This is a note-taking epic story about how I updated the Mozc package for the upcoming forky release.

Mozc was upgraded from 2.29.5160.102 to 3.33.6133 first, and then to 3.35.6354.
3.35.6354 finally entered testing.

Mozc 3.35.6354 may be shipped for Debian 14 (forky).

It was not a straight road. There was a lot of trial and error on the way.
This article explains it in the order listed below.

* Motivation to update Mozc
* bazel-bootstrap was upgraded to 7.7.1 on unstable
* The blockers for updating Mozc
* Choose the target version of Mozc
* Revisit existing patchsets for 3.33.6133
* Mozc 3.33.6133 on experimental
* Mozc 3.33.6133 on unstable
* Mozc 3.33.6133 after the unstable upload
* Develop dh-bazel
* Mozc 3.34.6239 on experimental
* Mozc 3.35.6354 on experimental
* Mozc 3.35.6354 on unstable
* Mozc 3.35.6354 on testing
* Mozc and future in Debian
* OT: Hardware breakage

## Motivation to update Mozc

For a long time, Mozc on Debian stayed at 2.29.5160.102.

In 2024, I updated Mozc from 2.28.4715.102 to 2.29.5160.102 while fixing the following bug.

[https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1085173:title]

But that was the end of the road with GYP.
Upstream had already switched from GYP to Bazel, and released 3.x versions after that.
On Debian, we kept a lot of patches to build Mozc with GYP.
We even restored build options that upstream had already removed.
We also had to move from the GTK2 renderer to the GTK3 renderer by our own patch.

The gap between Debian and upstream got bigger and bigger, and the patches got harder to keep.
That was why I wanted to update Mozc to a newer version again.

However, bazel-bootstrap on Debian was 4.x.
It could not meet the Bazel version that newer Mozc requires,
so there was nothing I could do.

## bazel-bootstrap was upgraded to 7.7.1 on unstable

In June 2026, I found that bazel-bootstrap was upgraded to 7.7.1.
It was completely unexpected, and that was great news for Mozc.

Mozc is (IMHO) the de facto standard input method editor for Japanese.
Most Japanese users use it by default on Linux desktops.

(Even though the frontend input method framework is different, the background engine is Mozc in most cases -
ibus-mozc for task-japanese-gnome-desktop, fcitx5-mozc for task-japanese-kde-desktop in Debian)

I thought that we could finally switch from GYP to Bazel,
so I started to look into how to build Mozc with Bazel.

## The blockers for updating Mozc

But it was not an easy task.
If you wanted to package the latest Mozc, there were many blockers.

* It was not clear which version of Mozc was the best target
  (the latest one needed Bazel 9.x, but older ones need patches to work with newer abseil on Debian)
* Newer abseil and protobuf were required
* Renderer was changed to Qt. GTK renderer was removed
* Revise existing patchsets (e.g. for UIM, for Fcitx)

That was not all.

## Choose the target version of Mozc

The first thing I did was to find which version of Mozc to target.

Here is the list of Mozc releases at that time (July 2026).

* 2.29.5160.102 (on Debian)
* 2.29.5268.102
* 2.29.5374.102
* 2.29.5544.102
* 2.30.5544.102
* 2.31.5712.102
* 2.31.5851.102
* 2.32.5994.102
* 3.33.6089
* 3.33.6133
* 3.34.6239 (Latest)

The latest one, 3.34.6239, required Bazel 9.x.
But bazel-bootstrap on Debian was 7.7.1, so I did not consider it at that time.

Next, I looked at 2.31.5712.102, because it started to support Bazel 8.0.0.
I thought it would be easier to handle, but it targets older abseil.
That meant it would require a lot of patches to work with newer abseil on Debian.

Then I looked at 3.33.6133. It requires Bazel 8.x, but I thought that if it
did not use macros or other features specific to Bazel 8 or 9, it might still
build with Bazel 7.7.1.

As a result, I chose 3.33.6133 as the target.
It may look like too big a jump from 2.29.5160.102, but it was the practical choice.

## Revisit existing patchsets for 3.33.6133

Next, I needed to revisit the existing patchset for 2.29.5160.102.
There were 18 numbered patches, plus an Fcitx5 backport. They covered GYP,
the GTK renderer, uim and Fcitx integration, data files, and FTBFS fixes for
newer abseil and protobuf.

* 0001-Support-uim.patch
  * Ported to 3.33 at first, but dropped later because uim upstream now provides uim-mozc
* 0002-Support-fcitx.patch
  * Replaced with the Fcitx5 patch from [fcitx/mozc](https://github.com/fcitx/mozc)
* 0003-Change-compiler-from-clang-to-gcc.patch
  * Not needed anymore
* 0004-Add-usage_dict.txt.patch
  * Required. Updated to japanese-usage-dictionary 2025-01-25
* 0005-Enable-verbose-build.patch
* 0006-Update-gyp-using-absl.patch
* 0007-common.gypi-Use-command-v-instead-of-which.patch
* 0009-protobuf.gyp-Add-latomic-to-link_settings.patch
* 0012-Enable-use_gyp_for_ibus_build-again.patch
  * Not needed anymore, because we build Mozc with Bazel
* 0008-renderer-Convert-Gtk2-to-Gtk3.patch
* 0011-enable-deprecated-gtk-renderer.patch
  * Not needed anymore, because 3.33 uses the Qt renderer
* 0010-Fix-the-compile-error-of-ParseCommandLineFlags-with.patch
* 0013-ibus-drop-needless-client_mock.patch
* 0014-protobuf-revert-internal-cleanup.patch
* 0015-uim-mozc-fix-ftbfs.patch
* 0016-Fix-FTBFS-with-absl-20240722.0.patch
* 0017-Fix-FTBFS-CPP20-FCITX5-RISCV.patch
* 0018-Fix-FTBFS-with-absl-20260107.0.patch
  * Not needed anymore for 3.33
* fcitx5-backport/e13338a41329f58e724801771f0cecf7338e24fb.patch
  * Merged into the new Fcitx5 patch

The biggest decision here was not to use the GTK3 renderer patch.
Ubuntu had a patch to switch the renderer from GTK2 to GTK3,
and Debian also applied it to 2.29.5160.102.
It was the work of Ubuntu developers, so I hesitated to throw it away.
But if we kept the GTK renderer, Debian would go further away from upstream again.
To avoid that, I decided to move to the Qt renderer like upstream.

On the other hand, some new patches were required for 3.33.

* Bazel 7.7.1 does not accept `//visibility:public` with other values, but Bazel 8.x or later does
* FTBFS with newer protobuf, abseil and C++ toolchain on Debian
* Icons from fcitx-artwork and Material Design Icons
* Zip code data, so that you can convert a zip code into an address

Finally, the patchset for 3.33.6133 became much smaller.

* 0001-Support-fcitx5.patch
* 0002-fcitx-artwork.patch
* 0003-fcitx5-integration.patch
* 0004-fix-mozc-visibility.patch
* 0005-fix-mozc-ftbfs.patch
* 0006-Add-usage_dict.txt.patch
* 0007-Add-material-icons.patch
* 0008-Add-zip-code-data.patch

## Mozc 3.33.6133 on experimental

The first upload was not the end of the work.
Once the package was installed on real desktops, many small problems appeared.
There were many combinations to test: ibus, fcitx5 and uim as the input method
framework, and GNOME, KDE, Xfce and others as the desktop environment.
A problem could appear only in one of those combinations.
I uploaded ten experimental versions in total, and fixed them one by one.

* Switched from GYP to Bazel 7.7.1, added offline adapter modules, and modernized packaging
  (debhelper 14, Qt6 renderer, dropped `fcitx-mozc` and 32-bit architectures). (~exp1)
* Refreshed the patchset and dropped the old GYP/GTK patches. (~exp1)
* Dropped `uim-mozc` because of a `mozc_tool` double-destructor crash, then revived it
  after fixing the SEGV and added `libmozc-protocol` for private shared libraries. (~exp3, ~exp4)
* Reworked the fcitx5-mozc icon resources, from 16x16 images to SVG icons from
  `fcitx-artwork`, and fixed the tray icon regression. (~exp5, ~exp8, ~exp9, ~exp10)
* Applied DFSG review feedback, fixed `uscan`, and cleaned up copyright. (~exp5, ~exp6)
* Updated the zip code data, most recently to 2026-08-31. (~exp2, ~exp10)

After ~exp10, I had no more known problems to fix. The package was ready for unstable.

## Mozc 3.33.6133 on unstable

The biggest change in this upload was that `uim-mozc` moved from
`src:mozc` to `src:uim`.

During the experimental phase, `uim-mozc` was still built from `src:mozc`.
It was the source of the `mozc_tool` crash, and I had to drop and revive it.
It was dropped in ~exp3, revived in ~exp4, and remained in the package
through ~exp10.
In the meantime, I learned that uim started to provide its own implementation
of `uim-mozc`. It was a different implementation from the one in `src:mozc`,
and it was designed to be used loosely coupled with Mozc.
uim 1:1.9.8-1 added the `uim-mozc` binary package, together with
`uim-gtk4-immodule` and `uim-wayland`, on 2026-09-29,
before Mozc 3.33.6133+ds1-0.1 entered unstable.
Because of that design, the old in-process `uim-mozc` patchset was no longer
necessary.

For that reason, 3.33.6133+ds1-0.1 dropped the `uim-mozc` binary package and
the uim patches from `src:mozc`. `uim-mozc` itself did not disappear;
it is now provided by `src:uim`.
This also made `libmozc-protocol` unnecessary; it had been introduced for the
old `uim-mozc` setup. The `libmozc-protocol` package was removed in this upload,
and the leftover `debian/libmozc-protocol.install` was dropped in 3.33.6133+ds1-0.2.

Moving `uim-mozc` to `src:uim` also meant that I had to get deeply involved in
uim's packaging, which I had hardly touched before. I had to add the
`uim-mozc` binary package to uim, enable its build option, and fix
architecture and desktop integration issues.

This was not my work alone. NOKUBI Takatsugu (knok), the uim maintainer, and
HIGUCHI Daisuke (dai) worked with me on the packaging and reviewed the changes.

## Mozc 3.33.6133 after the unstable upload

3.33.6133+ds1-0.1 was not the end of the unstable work.
There were two more uploads before the package settled.

3.33.6133+ds1-0.2 was uploaded on 2026-10-15.
The DFSG team reviewed the package and pointed out some issues in
`debian/copyright`. I applied the feedback.
This upload also dropped the leftover `debian/libmozc-protocol.install`,
which was no longer used after `uim-mozc` moved to `src:uim`.

3.33.6133+ds1-0.3 was uploaded on 2026-11-30.
The RM request pointed out that the Build-Depends should use
`architecture-is-64-bit`. I applied it and uploaded 0.3.
I also fixed the salsa CI problem around this time.

Mozc 3.33.6133+ds1-0.3 migrated to testing on 2026-12-15.
It was blocked for a while because uim and mozc had a circular dependency,
but the migration went through without a force-hint.

On the uim side, `uim-mozc` also needed several changes around the migration.

* uim 1:1.9.8-2 fixed the `Architecture` field of `uim-mozc` for the
  architectures supported by Mozc.
* uim 1:1.9.9-1 fixed candidate window page navigation in `uim-mozc`
  (Closes: #1148776).
* uim 1:1.9.9-2 updated the `uim-mozc` architecture list to the 64-bit
  little-endian architectures supported by Mozc (Closes: #1150813).
* uim 2.0.0 followed later, and `uim-mozc` continued to be provided by
  `src:uim`.

In parallel, I was also testing 3.34.6239 and 3.35.6354 in experimental.

## Develop dh-bazel

Packaging Mozc with Bazel made me realize that Debian lacked a common way
to build Bazel-based software with debhelper.

Mozc no longer used GYP. Its build was driven by Bazel, and Bazel wanted to
fetch external modules from the Bazel Central Registry. In Debian, the build
must work offline and use the libraries already packaged in the archive.
I had to translate each Bazel module into a Debian package or a local adapter,
and the same kind of logic was needed in every Bazel package.

In September 2026, I wrote a small prototype of `dh-bazel` as a debhelper
buildsystem. It allowed Mozc's `debian/rules` to use the usual debhelper
interface:

```makefile
%:
	dh $@ --buildsystem=bazel

override_dh_auto_build:
	dh_auto_build -- //:hello
```

`dh-bazel` ran Bazel with a common set of startup and command options, so
each package did not need to repeat them. I posted the prototype to the
debian-bazel mailing list and used it to build Mozc locally.

The first version was only a thin wrapper. The next step was to handle
external modules. `dh-bazel` bundled adapter modules for common dependencies
and accepted `DH_BAZEL_OVERRIDE_MODULES` to replace a Bazel module with a
Debian system library. For modules that were not covered, it added
`DH_BAZEL_PKGCONF_MODULES`, which searched `pkg-config` and fell back to the
Build-Depends field.

It was still not perfect. `dh-bazel` could not resolve every dependency, and
it only handled the build step. The maintainer still had to list the built
files in `debian/*.install`. But it removed a lot of repeated Bazel setup
from Mozc's rules and made the package easier to maintain.

I talked about the progress at the Tokyo Debian meetup in November 2026 and
asked for feedback on the debian-bazel mailing list. At the end of November
2026, `dh-bazel` 0.10.1 was accepted into unstable, closing
[ITP #1154961](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1154961).
Mozc's Debian packaging started using `dh-bazel` for the unstable upload of
3.35.6354. The experimental upload of 3.35.6354 was still built without it.
The `dh-bazel` package is now maintained by the Debian Bazel Team.
Demand for it is still limited, so I moved it into maintenance mode and will
only add features needed for Mozc packaging.

## Mozc 3.34.6239 on experimental

Mozc 3.34.6239+ds1-0.1~exp1 was also uploaded to experimental on 2026-10-17.
Mozc 3.34.6239 requires Bazel 9.x. However, Mozc did not use features
specific to Bazel 8 or 9, so it could still be built with Bazel 7.7.1.
Since 3.33 had already switched the build system to Bazel, upgrading from
3.33 to 3.34 was not much extra work.

## Mozc 3.35.6354 on experimental

Mozc 3.35.6354 could also be built with Bazel 7.7.1.
Mozc 3.35.6354+ds1-0.1~exp1 was uploaded to experimental on 2026-10-31.
This upload did not use `dh-bazel` yet; it was built with the previous
manual Bazel setup.

This upload added adapter modules for abseil-py, google_benchmark and re2
under `debian/third_party/`, added missing dependencies on re2 and
python3-absl, refreshed the Fcitx5 patch, and fixed FTBFS with Mozc 3.35.6354.

## Mozc 3.35.6354 on unstable

Now that Mozc 3.33.6133 had finally migrated to testing, I started to prepare
Mozc 3.35.6354 for unstable. However, the work was interrupted by a
bazel-bootstrap bug.

bazel-bootstrap 7.7.1+ds-9 stopped working: the Bazel server crashed during
startup and the gRPC transport failed.
The previous 7.7.1+ds-8 had built the same source tree.
The root cause was an incompatibility between libnetty-java 1:4.1.140-1 and
libgrpc-java. I reported it as
[bug #1157651](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157651)
and the libgrpc-java side as
[bug #1157713](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1157713).

A fix was to backport the netty HTTP/2 headers change to grpc-java
([MR!3](https://salsa.debian.org/java-team/grpc-java/-/merge_requests/3)).

While bazel-bootstrap was broken, I could not build Mozc for unstable.
I used that time to work on switching Mozc's packaging to `dh-bazel`, which
I had originally planned to do later.

After the fix landed, bazel-bootstrap worked again.
Mozc 3.35.6354, which uses `dh-bazel`, was then uploaded to unstable.

## Mozc 3.35.6354 on testing

Mozc 3.35.6354 finally migrated to testing.

## Mozc and future in Debian

This journey left Mozc in a much better shape.

* `dh-bazel` simplified the Bazel-related parts of the packaging, so
  `debian/rules` no longer needs to repeat the same Bazel setup.
* Jumping from 2.29.5160.102 to 3.35.6354 instead of following every
  intermediate release reduced the patchset from 18 patches to a much smaller
  set; most of the old GYP and GTK patches are gone.
* `uim-mozc` was separated from `src:mozc` and is now provided by `src:uim`,
  so the uim patches are no longer needed either.

Overall, Mozc is now much easier to maintain in Debian.

There are still some dependency issues for future updates.

For example, protobuf 3.25.4 on experimental depends on older absl
20230802, so it must be rebuilt against absl 20240722.0.

We also need to consider how users migrate from the old GTK renderer to
the Qt renderer.

## OT: Hardware breakage

This episode happened while I was fixing the Mozc package.

While building Mozc, g++ started to cause SEGV randomly.
At first I wondered why it failed, but digging further, I found that
a memory module was corrupted.

So, after all that effort to catch up with Mozc, what I lost was not
my patience but 32GB of memory modules. :-<
