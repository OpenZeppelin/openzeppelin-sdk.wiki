# Git branching policies

_How we handle branches in this project_

## master

The `master` branch tracks the latest development efforts. Any new features are to be developed here, and by default all pull requests should target this branch. This branch should always be stable, in the sense that all tests should pass, but it may not be ready for production use. This branch should never be rewritten.

## next

In case we are setting up major breaking changes for an upcoming release that should not intrude in `master`, we may set up a `next` branch to work on the next major release while we keep `master` for the current one. `master` should be merged into `next` regularly. This branch should never be rewritten, only deleted when `master` takes it place.

## feature/bug/doc/etc

All new features or bugfixes should be developed on a feature branch. These branches must be prefixed by a keyword describing their kind (such as feature, bug, docs, etc), and may be postfixed with the issue number, as in `feature/some-feature-#123`. These branches can be force-pushed and rewritten, and are squashed before being merged into master. They are typically owned by a single developer, and should not live for more than a few weeks.

## larger features

Sometimes a feature is not being implemented by a single dev, takes several weeks to be implemented, and is to be managed via pull requests as well. In this case, a dedicated branch can be set up. This branch should never be rewritten during its lifetime.

## release

A release branch for a major or minor release can be created to add new commits on top of the release. For instance, if `v1.0.0` is tagged on master and a critical issue is found, branch `release/1.0` can be created from that tag, so the fix is added and `v1.0.1` is tagged on it. Keep in mind that all bugfixes on release branches must be cherry-picked to master as well.
