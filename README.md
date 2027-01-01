# Auris packages

Packages for Auris Micro OS. This repository is the official Auris marketplace, with the names
`auris-...`. It is a Cargo registry made of plain files. Everyone can read it and use the packages.
Who can push to it can publish.

> **Everything published here is public, and stays public.** A version cannot be taken back, because
> other people may already have a copy. Do not publish a package that has to stay private.

**Status:** no package is published yet. The address `pkg.auris.knoxpo.com` does not work over HTTPS
yet, so Cargo cannot fetch from it. The marketplace commands are not in a release of Auris yet.

## Use a package

The official marketplace is built into Auris, so there is nothing to set up. In your project:

```bash
auris add auris-<name>
```

It shows what comes along before it changes anything.

### Pump and motor preview

The `0.1.0-preview.1` packages support board-selected `auris-pump` and `auris-motor` devices.
With the matching Auris CLI, choose a controller in the board file and run `auris build`.
It installs the selected dependencies automatically. Commit the generated `.auris/drivers`
package, `Cargo.toml` and `Cargo.lock` with your project.

See the [board examples and controller list](https://github.com/knoxpo/auris-micro-os/blob/edb188af391e8b84f269322e9b3b49729c2b80d8/docs/actuators.md)
and [package source](https://github.com/knoxpo/auris-micro-os/tree/1672faa47dff9a06b34da54467b0add7c595488e/packages).
These previews have software and emulator coverage. Hardware timing, fault response and pump
calibration still need physical verification.

## Publish a package

Once on each computer, to get your clone in `~/.auris/marketplaces/knoxpo/auris-packages`:

```bash
auris marketplace add knoxpo/auris-packages
```

The name of the package starts with `auris-`, must not be the name of a part of Auris itself, and its
`Cargo.toml` says `publish = ["auris"]`. Commit everything, then run this in the folder of the package:

```bash
auris publish
```

It checks and packs the package and makes one commit in your clone. Look at the list of packed files
that it prints. Nothing is public until you push, and after that it is for good:

```bash
git -C ~/.auris/marketplaces/knoxpo/auris-packages push
```

## The old setup

If you set up a computer for this repository by hand before, remove `[registries.auris-private]`,
`[source.auris-private]` and `[source.checkout]` from `~/.cargo/config.toml`. Otherwise Cargo may
still read your old clone.

## Rules

- Never change or replace a published version, and never delete one. Publish a new version instead.
  A bad version can be marked `"yanked":true` in its index line.
- Never force a push.
- Put no key, password, token or personal data into a package. Everyone in the world can read it.

## Files

- `marketplace.toml` says the prefix and the address. The address goes into the `Cargo.lock` of every
  project that uses a package from here, so it must not change.
- `index/` has one file for each package, with its versions and checksums.
- `*.crate` are the packages.
