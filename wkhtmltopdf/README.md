# wkhtmltopdf for Ubuntu 26.04

Ubuntu 24.04's `wkhtmltopdf`, rebuilt as native packages for Ubuntu 26.04 (amd64).

## Why

Ubuntu removed `wkhtmltopdf` and the QtWebKit engine it is built on in 25.04, following Debian: upstream is archived
and QtWebKit is unmaintained (Debian bug 1091821, LP 2100639).

The upstream `wkhtmltox` release is not a substitute.
It bundles a patched Qt 4 WebKit (AppleWebKit 534.34), where Ubuntu 24.04's package uses the system Qt 5 WebKit
(AppleWebKit 602.1).
The older engine has no ES6 (arrow functions, `let`/`const`, classes, template literals, `Promise`, `Map`), which
silently truncates printouts whose templates use it, and it lays out and scales pages differently.

These packages are the Ubuntu 24.04 build of `wkhtmltopdf` on the same engine source, so printouts render as they did
on 24.04.

## Packages

| File | Source |
|---|---|
| `libqt5webkit5_5.212.0~alpha4-42_amd64.deb` | `qtwebkit-opensource-src` 5.212.0~alpha4-42, the last revision Debian and Ubuntu published |
| `wkhtmltopdf_0.12.6-2build2_amd64.deb` | `wkhtmltopdf` 0.12.6-2build2 from Ubuntu 24.04, unmodified |

SHA-256:

```
4a4954c8c9402894c9ac3dd962471ce1f29a6e7de0936067e577ac327f3f1829  libqt5webkit5_5.212.0~alpha4-42_amd64.deb
4279da4efb3c878a068a089243668cdbe29544b2d896f0e45a7bd45044232abc  wkhtmltopdf_0.12.6-2build2_amd64.deb
```

The 24.04 QtWebKit revision (`-36`) does not compile against 26.04's ICU and GCC; `-42` is the same upstream tarball
with Debian's build fixes.
No source is patched here.

## Install

Install both files with apt so that their dependencies are resolved from the 26.04 repositories:

```sh
apt-get install -y --no-install-recommends \
    ./libqt5webkit5_5.212.0~alpha4-42_amd64.deb \
    ./wkhtmltopdf_0.12.6-2build2_amd64.deb
```

- The binary is `/usr/bin/wkhtmltopdf`.
- It renders without an X server, so `xvfb-run` is not needed.
- Fonts are not a dependency: install the same font packages wherever output must match.

## Known users

Both install the packages in their `Dockerfile`, pinned to a commit of this repository:

- [`GoodXSoftware/goodxweb`](https://github.com/GoodXSoftware/goodxweb)
- [`GoodXSoftware/db_schema`](https://github.com/GoodXSoftware/db_schema)

## Rebuild

```sh
docker build --target debs --output type=local,dest=. .
```

QtWebKit takes about an hour on 4 cores.
The build is not bit-for-bit reproducible, so update the checksums above whenever the files are replaced.

`libqt5webkit5` depends on the exact Qt build it was compiled against (`qtbase-abi-5-15-18`).
When 26.04 ships a newer Qt 5, apt refuses to install it until it is rebuilt.

## Verification

Rendered on a clean `ubuntu:26.04` with `--no-install-recommends` and compared against Ubuntu 24.04's own
`wkhtmltopdf`: a JS and CSS feature probe, the general examination printout and the periodontal chart, the latter two
with synthetic data.
All pages matched pixel for pixel at 150 dpi.

## Caveats

- QtWebKit receives no security updates. Render trusted content only.
- Qt, ICU, FreeType and HarfBuzz are 26.04's versions, newer than on 24.04. Complex scripts or unusual fonts are
  untested.

## Licence

`wkhtmltopdf` is LGPL-3.0 and QtWebKit is LGPL-2.1 with BSD-licensed parts.
The corresponding sources are the Ubuntu source packages the `Dockerfile` downloads.
