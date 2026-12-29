# Auris packages

Private packages for Auris Micro OS. This repository is a Cargo registry made of plain files. Who can
read it can use the packages, and who can push to it can publish.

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

Its name starts with `auris-`, and must not be the name of a part of Auris itself. In the folder of the
package, run `auris publish`. It makes one commit in your clone. Look at the list of packed files that it
prints, then run `git push` in the clone.

## Rules

- Never change or replace a published version, and never delete one. Publish a new version instead.
- Never force a push.
- Put no key, password or token into a package. Everyone who can read this repository would have it.

## Files

- `index/` has one file for each package, with its versions and checksums.
- `*.crate` are the packages.
- `prefix` holds the word that every package name starts with.
