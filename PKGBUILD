pkgname=parallel
pkgver=20250822
pkgrel=1
pkgdesc="A shell tool for executing jobs in parallel"
arch=('x86_64')
url="https://www.gnu.org/software/parallel"
license=('GPL-3.0-only')
depends=(
    'perl'
    'procps-ng'
)
source=(https://ftp.gnu.org/gnu/parallel/${pkgname}-${pkgver}.tar.bz2
    0001-Remove-citation-things.patch)
sha256sums=(019d328722867cffe918c449364308c0df048456c69299b91451a3e6fac9167a
    04b86094db3741eb880682819288ae21245c973dd9df0e01cd15f028a584caf4)

prepare() {
    cd ${pkgname}-${pkgver}

    patch -Np1 -i ${srcdir}/0001-Remove-citation-things.patch
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
