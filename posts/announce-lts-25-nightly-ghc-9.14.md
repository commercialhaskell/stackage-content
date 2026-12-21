---
author: Jens Petersen
title: LTS 25 release for ghc-9.12 and Nightly now on ghc-9.14
description: Stackage LTS 25 (ghc-9.12.5) has been released and Stackage Nightly moved to ghc-9.14.2.
timestamp: 2026-12-21T04:00:00Z
---

## Stackage LTS 25 has been released

The Stackage team is very happy to announce that
[Stackage LTS version 25](https://www.stackage.org/lts-25.0) has been released, based on stable GHC version 9.12.5.

LTS 25 includes many
[package changes](https://www.stackage.org/diff/lts-24.73/lts-25.0), and
3975 packages! I think this is the biggest LTS release we have ever done.
Thank you for all your contributions to `nightly` that made this
possible: the initial release was prepared by Jens Petersen.
The closest nightly snapshot to lts-25.0 is
[nightly-2026-12-19](https://www.stackage.org/diff/nightly-2026-12-19/lts-25.0).

If your package is missing from LTS 25 and can build there,
please add it or re-enable it by opening a PR in
[lts-haskell](https://github.com/commercialhaskell/lts-haskell/) to the
[build-constraints/lts-25-build-constraints.yaml](https://github.com/commercialhaskell/lts-haskell/blob/master/build-constraints/lts-25-build-constraints.yaml) file, or open an issue to ask.

## Stackage Nightly is updated to ghc-9.14.2

At the same time we are excited to move [Stackage
Nightly](https://www.stackage.org/nightly) to GHC 9.14.2: the initial snapshot
release is [nightly-2026-12-20](https://www.stackage.org/nightly-2026-12-20).
Current `nightly` has over 3000 packages, and we expect that number to grow over
the coming weeks and months: we welcome your contributions and help with this.
This initial release build was made by Jens Petersen (around 37 commits).

A number of packages have been disabled with the switch to a new GHC version.
You can see all the
[changes](https://www.stackage.org/diff/nightly-2026-12-19/nightly-2026-12-20)
made relative to the preceding last 9.12 `nightly` snapshot.
Apart from trying to build yourself, the easiest way to understand why
particular packages are disabled is to look for their `< 0` lines in
[build-constraints.yaml](https://github.com/commercialhaskell/stackage/blob/master/build-constraints.yaml),
particularly under the `"Library and exe bounds failures"` section.
We also have some
[tracking issues](https://github.com/commercialhaskell/stackage/issues?q=is%3Aissue+is%3Aopen+label%3Aghc-9.14)
still open related to 9.14 core boot libraries.

This github [comment](https://github.com/commercialhaskell/stackage/pull/8219#issuecomment-7799065042) also identifies the primary blocking packages at this time.
Thank you to all those who have already done work updating their packages for ghc-9.14.

Adding or enabling your package to Nightly is just a simple
[pull request](https://github.com/commercialhaskell/stackage/blob/master/MAINTAINERS.md#adding-a-package)
to the large
[build-constraints.yaml](https://github.com/commercialhaskell/stackage/blob/master/build-constraints.yaml)
file.

If you have questions, you can ask in Stack and Stackage Matrix room (`#haskell-stack:matrix.org`) or open an issue.
