pkgname=cdparanoia
pkgver=10.2
pkgrel=1
pkgdesc="Compact Disc Digital Audio extraction tool"
arch=('x86_64')
url="https://www.xiph.org/paranoia/"
license=('GPL-2.0-or-later')
depends=('glibc')
options=('!makeflags' '!staticlibs')
source=(https://downloads.xiph.org/releases/cdparanoia/${pkgname}-III-${pkgver}.src.tgz
    cdparanoia-10.2-format-security.patch
    cdparanoia-10.2-ldflags.patch
    cdparanoia-r15388.patch)
sha256sums=(005db45ef4ee017f5c32ec124f913a0546e77014266c6a1c50df902a55fe64df
    a6f80215c801190dfcade6751d12235a1878ab6b5762260086e7f0ce1296bef4
    9b352a93ebedc7c523c76213756f98139ea3912162ee719ab0c5cc6648f94fe2
    d2bae645be1fd8e4b436a135c79503e65c4fd3b5e532076d02ae35b9792b8261)

prepare() {
    cd ${pkgname}-III-${pkgver}

    # Fix for 'private' becoming a reserved keyword as of GCC 4.3+
    patch -Np0 -i ${srcdir}/cdparanoia-r15388.patch
    # Add missing printf format strings for `-Wformat -Werror=format-security`
    patch -Np1 -i ${srcdir}/cdparanoia-10.2-format-security.patch
    # Use LDFLAGS
    patch -Np1 -i ${srcdir}/cdparanoia-10.2-ldflags.patch
}

build() {
    cd ${pkgname}-III-${pkgver}

    local configure_args=(
        --mandir=/usr/share/man
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-III-${pkgver}

    make prefix=${pkgdir}/usr MANDIR=${pkgdir}/usr/share/man LIBDIR=${pkgdir}/usr/lib64 install

    chmod -v 755 ${pkgdir}/usr/lib64/libcdda_*.so.0.10.2
}
