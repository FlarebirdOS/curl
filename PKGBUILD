pkgname=curl
pkgver=8.15.0
pkgrel=1
pkgdesc="command line tool and library for transferring data with URLs"
arch=('x86_64')
url="https://curl.se/"
license=('MIT')
depends=('glibc' 'openssl' 'zlib' 'zstd')
options=('!lto')
source=(https://curl.se/download/${pkgname}-${pkgver}.tar.xz)
sha256sums=(6cd0a8a5b126ddfda61c94dc2c3fc53481ba7a35461cf7c5ab66aa9d6775b609)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --with-openssl
        --without-libpsl
        --with-ca-path=/etc/ssl/certs
        ${configure_options}
    )

    ./configure ${configure_args[@]}

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    rm -rf docs/examples/.deps

    find docs \( -name Makefile\* -o  \
                 -name \*.1       -o  \
                 -name \*.3       -o  \
                 -name CMakeLists.txt \) -delete

    install -vdm755 ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    cp -v -R docs -T ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
