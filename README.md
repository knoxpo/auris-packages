# Auris packages

Packages for Auris Micro OS. This repository is a Cargo registry made of plain files. Everyone can
read it and use the packages. Who can push to it can publish.

> **Everything published here is public, and stays public.** A version cannot be taken back, because
> other people may already have a copy. Do not publish a package that has to stay private.

There is no web server. The address `packages.auris.knoxpo.com` below only names the registry, and
nothing answers there yet. It goes into the `Cargo.lock` of every project that uses a package from
here, so it must not change.

## Set up a computer

1. Clone this repository into your home folder, as `auris-packages`.
2. Add these lines to `~/.cargo/config.toml`. Write out the path in the last line, because Cargo does
   not know `~`.

```toml
[registries.auris-private]
index = "sparse+https://packages.auris.knoxpo.com/index/"

[source.auris-private]
registry = "sparse+https://packages.auris.knoxpo.com/index/"
replace-with = "checkout"

[source.checkout]
local-registry = "/Users/<you>/auris-packages"
```

Get new packages with `git pull`.

## Use a package

In the project: `auris add auris-<name>`

## Publish a package

Its name starts with `auris-`, and must not be the name of a part of Auris itself. In the folder of the
package, run `auris publish`. It makes one commit in your clone. Look at the list of packed files that it
prints. Nothing is public until you run `git push` in the clone, and after that it is for good.

## Rules

- Never change or replace a published version, and never delete one. Publish a new version instead.
- Never force a push.
- Put no key, password, token or personal data into a package. Everyone in the world can read it.

## Files

- `index/` has one file for each package, with its versions and checksums.
- `*.crate` are the packages.
- `prefix` holds the word that every package name starts with.
