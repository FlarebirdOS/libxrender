pkgname=libxrender
pkgver=0.9.12
pkgrel=1
pkgdesc="X Rendering Extension client library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('HPND-sell-variant')
depends=(
    'glibc'
    'libx11'
    'xorgproto'
)
source=(https://www.x.org/pub/individual/lib/libXrender-${pkgver}.tar.xz)
sha256sums=(b832128da48b39c8d608224481743403ad1691bf4e554e4be9c174df171d1b97)

build() {
    cd libXrender-${pkgver}

    local configure_args=(
        --disable-static
        --docdir=/usr/share/doc/libXrender-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXrender-${pkgver}

    make DESTDIR=${pkgdir} install
}
