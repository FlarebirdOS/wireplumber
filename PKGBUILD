pkgname=(
    wireplumber
    libwireplumber
    wireplumber-docs
)
pkgbase=wireplumber
pkgver=0.5.11
pkgrel=1
pkgdesc="Session / policy manager implementation for PipeWire"
arch=('x86_64')
url="https://pipewire.pages.freedesktop.org/wireplumber/"
license=('MIT')
makedepends=(
    'doxygen'
    'gcc-libs'
    'git'
    'glib2'
    'glib2-devel'
    'glibc'
    'gobject-introspection'
    'graphviz'
    'libpipewire'
    'lua'
    'meson'
    'pipewire'
    'python-breathe'
    'python-lxml'
    'python-sphinx'
    'python-sphinx_rtd_theme'
    'systemd'
    'systemd-libs'
)
source=(git+https://gitlab.freedesktop.org/pipewire/${pkgbase}.git#tag=${pkgver})
sha256sums=(35f3a6eb06ba49f08617cb456b1dc99b20e0130e33ceca51f4e8866a45f32548)

build() {
    cd ${pkgbase}

    local meson_args=(
        -D elogind=disabled
        -D system-lua=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_wireplumber() {
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
        'libpipewire'
        "libwireplumber=$pkgver-$pkgrel"
        'lua'
        'pipewire'
        'systemd-libs'
    )
    install=wireplumber.install

    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    _pick libw ${pkgdir}/usr/lib64/libwireplumber-${pkgver%.*}.so*
    _pick libw ${pkgdir}/usr/lib64/girepository-1.0
    _pick libw ${pkgdir}/usr/lib64/pkgconfig
    _pick libw ${pkgdir}/usr/include
    _pick libw ${pkgdir}/usr/share/gir-1.0

    _pick docs ${pkgdir}/usr/share/doc/wireplumber/html
}

package_libwireplumber() {
    pkgdesc+=" - client library"
    depends=(
        'gcc-libs'
        'glib2'
        'glibc'
        'libpipewire'
    )

    mv libw/* ${pkgdir}
}

package_wireplumber-docs() {
    pkgdesc+=" - documentation"

    mv docs/* ${pkgdir}
}
