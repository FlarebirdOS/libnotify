pkgname=(
    libnotify
    libnotify-docs
)
pkgbase=libnotify
pkgver=0.8.7
pkgrel=1
pkgdesc="Library for sending desktop notifications"
arch=('x86_64')
url="https://gitlab.gnome.org/GNOME/libnotify"
license=('LGPL-2.1-or-later')
depends=(
    'gcc-libs'
    'gdk-pixbuf'
    'glib2'
    'glibc'
)
makedepends=(
    'docbook-xsl'
    'git'
    'glib2-devel'
    'gobject-introspection'
    'gtk4'
    'meson'
    'python-gi-docgen'
    'xmlto'
)
source=(git+https://gitlab.gnome.org/GNOME/libnotify.git#tag=${pkgver})
sha256sums=(f3802bccf64c6697e2745d1764bd9cde15bf4f4e3cbd6e0a59a1c9e0c32e461b)

prepare() {
    cd ${pkgbase}

    # Use external Xvfb
    sed -i "/xvfb_run, '-a'/d" tests/meson.build
}

build() {
    cd ${pkgbase}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_libnotify() {
    cd ${pkgbase}

    ${meson_install} ${pkgdir}

    _pick libnotify-docs ${pkgdir}/usr/share/doc
}

package_libnotify-docs() {
    pkgdesc+=" (documentation)"
    depends=()

    mv libnotify-docs/* ${pkgdir}
}
