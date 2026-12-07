# syntax=docker/dockerfile:1

# Builds Ubuntu 24.04's wkhtmltopdf and the QtWebKit it needs as native
# packages for Ubuntu 26.04. See README.md.
#
#   docker build --target debs --output type=local,dest=. .

FROM ubuntu:26.04 AS builder

SHELL ["/bin/bash", "-ec"]

ENV DEBIAN_FRONTEND=noninteractive
# CMake 4 refuses the cmake_minimum_required versions the QtWebKit sources
# declare.
ENV CMAKE_POLICY_VERSION_MINIMUM=3.5
ENV DEB_BUILD_OPTIONS='nocheck parallel=4'

# Only source packages come from 24.04 (noble); every binary dependency is
# 26.04's own.
RUN <<'END'
    cat > /etc/apt/sources.list.d/noble-src.sources <<'SRC'
Types: deb-src
URIs: http://archive.ubuntu.com/ubuntu/
Suites: noble noble-updates noble-security
Components: universe
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
SRC
    apt-get update
    apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        devscripts \
        dpkg-dev \
        equivs \
        fakeroot
END

WORKDIR /src

FROM builder AS qtwebkit

# 5.212.0~alpha4-42 is the last revision Debian and Ubuntu published: the
# upstream tarball 24.04 uses, plus build fixes for newer ICU and GCC.
RUN <<'END'
    base='https://launchpad.net/ubuntu/+archive/primary/+sourcefiles'
    base+='/qtwebkit-opensource-src/5.212.0~alpha4-42'
    curl -fsSL -O "$base/qtwebkit-opensource-src_5.212.0~alpha4.orig.tar.xz"
    curl -fsSL -O "$base/qtwebkit-opensource-src_5.212.0~alpha4-42.debian.tar.xz"
    curl -fsSL -O "$base/qtwebkit-opensource-src_5.212.0~alpha4-42.dsc"
    sha256sum --check <<'SUMS'
9ca126da9273664dd23a3ccd0c9bebceb7bb534bddd743db31caf6a5a6d4a9e6  qtwebkit-opensource-src_5.212.0~alpha4.orig.tar.xz
76f0d1ac5e1d4035445ab5016c873a53adf4c4b4c88f02d5988897aecac4f0ec  qtwebkit-opensource-src_5.212.0~alpha4-42.debian.tar.xz
SUMS
    dpkg-source --no-check -x qtwebkit-opensource-src_*.dsc
    cd qtwebkit-opensource-src-*/
    mk-build-deps -i -r -t 'apt-get -y --no-install-recommends' \
        --build-dep debian/control
    dpkg-buildpackage -B -uc -us
END

FROM qtwebkit AS wkhtmltopdf

RUN <<'END'
    apt-get install -y --no-install-recommends \
        ./libqt5webkit5_*.deb ./libqt5webkit5-dev_*.deb
    apt-get source wkhtmltopdf=0.12.6-2build2
    cd wkhtmltopdf-*/
    mk-build-deps -i -r -t 'apt-get -y --no-install-recommends' debian/control
    dpkg-buildpackage -b -uc -us
    mkdir /debs
    cp /src/libqt5webkit5_*.deb /src/wkhtmltopdf_*.deb /debs/
END

FROM scratch AS debs

COPY --from=wkhtmltopdf /debs/ /
