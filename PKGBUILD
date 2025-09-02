pkgname=curl
pkgver=8.15.0
pkgrel=2
pkgdesc="command line tool and library for transferring data with URLs"
arch=('x86_64')
url="https://curl.se/"
license=('MIT')
depends=(
    'brotli'
    'ca-certificates'
    'glibc'
    'krb5'
    'libidn2'
    'nghttp2'
    'libpsl'
    'libssh2'
    'openssl'
    'zlib'
    'zstd'
)
source=(https://curl.se/download/${pkgname}-${pkgver}.tar.xz)
sha256sums=(6cd0a8a5b126ddfda61c94dc2c3fc53481ba7a35461cf7c5ab66aa9d6775b609)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --with-ca-path=/etc/ssl/certs
        --disable-ldap
        --disable-ldaps
        --disable-manual
        --enable-ipv6
        --enable-threaded-resolver
        --enable-websockets
        --with-gssapi
        --with-libssh2
        --enable-versioned-symbols
        --with-openssl
        --with-openssl-quic
        --with-fish-functions-dir=/usr/share/fish/vendor_completions.d/
        --with-zsh-functions-dir=/usr/share/zsh/site-functions
        ${configure_options}
    )

    ./configure ${configure_args[@]}

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    make -C scripts DESTDIR=${pkgdir} install

    rm -rf docs/examples/.deps

    find docs \( -name Makefile\* -o  \
                 -name \*.1       -o  \
                 -name \*.3       -o  \
                 -name CMakeLists.txt \) -delete

    install -vdm755 ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    cp -v -R docs -T ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
