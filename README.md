# debs

Prebuilt Debian packages that GoodX Docker images need and the Ubuntu repositories do not provide.

Images download a package by URL, pinned to a commit of this repository, and verify its checksum before installing.

## This repository is public

It is public so that image builds can download from it without credentials.
Never commit sensitive information: no credentials, keys, internal hostnames, customer data or proprietary source.

## Layout

Each package has its own directory containing:

- `Dockerfile`: builds the packages from source.
- `README.md`: why the package is needed, its checksums and its known users.
- The built `.deb` files.

## Packages

- [`wkhtmltopdf`](wkhtmltopdf/README.md): Ubuntu 24.04's `wkhtmltopdf`, rebuilt for Ubuntu 26.04.

## Changing a package

Commits that images pin must stay reachable, so never rewrite or delete history that has been published.
When the files in a directory change, update the checksums in its `README.md`, then update the pinned commit and
checksums in each known user.
