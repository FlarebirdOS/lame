pkgname=lame
pkgver=3.100
pkgrel=1
pkgdesc="A high quality MPEG Audio Layer III (MP3) encoder"
arch=('x86_64')
url="http://lame.sourceforge.net"
license=('LGPL-2.1-or-later')
depends=('ncurses')
makedepends=('nasm')
source=(https://downloads.sourceforge.net/lame/${pkgname}-${pkgver}.tar.gz
    ${pkgname}.pc.in)
sha256sums=(ddfe36cab873794038ae2c1210557ad34857a4b6bdc515785d1da9e175b1da1e
    8d2d5f445ba6c45862e68c3395a25e4f70f365882a5bca2e38650412a870b4e3)

prepare() {
    cd ${pkgname}-${pkgver}

    sed -i -e 's/^\(\s*hardcode_libdir_flag_spec\s*=\).*/\1/' configure

    sed -e "s/VERSION/${pkgver}/" ${srcdir}/${pkgname}.pc.in > ${pkgname}.pc
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --enable-mp3rtp
        --disable-static
        --enable-nasm
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} pkghtmldir=/usr/share/doc/${pkgname}-${pkgver} install

    install -vDm 644 ${pkgname}.pc -t ${pkgdir}/usr/lib64/pkgconfig/
}