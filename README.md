# Auris packages

Private packages for Auris Micro OS. This repository will be a Cargo registry made of plain files.

It is not ready yet. The web address and the package prefix have to be chosen first, because every
project that uses a package from here stores the address.

- `index/` will have one file for each package, with its versions and checksums.
- The `.crate` files will be the packages themselves.

`auris publish` will add packages. Do not change or replace a published version by hand.
