pkgname=(
    rtaudio
    rtaudio-docs
)
pkgbase=rtaudio
pkgver=6.0.1
pkgrel=1
pkgdesc="A set of C++ classes that provide a common API for realtime audio input/output."
arch=('x86_64')
url="https://github.com/thestk/rtaudio"
license=('LicenseRef-RtAudio')
makedepends=(
    'alsa-lib'
    'doxygen'
    'gcc-libs'
    'glibc'
    'libpulse'
    'meson'
    'pipewire-jack'
)
source=(https://github.com/thestk/rtaudio/archive/${pkgver}/${pkgbase}-${pkgver}.tar.gz)
sha256sums=(7206c8b6cee43b474f43d64988fefaadfdcfc4264ed38d8de5f5d0e6ddb0a123)

build() {
    cd ${pkgbase}-${pkgver}

    local meson_args=(
        -D core=disabled
        -D dsound=disabled
        -D asio=disabled
        -D wasapi=disabled
        -D docs=true
        -D install_docs=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_rtaudio() {
    depends=(
        'alsa-lib'
        'gcc-libs'
        'glibc'
        'libpulse'
        'pipewire-jack'
    )

    cd ${pkgbase}-${pkgver}

    ${meson_install} ${pkgdir}

    _pick ${pkgbase}-docs ${pkgdir}/usr/share/doc
}

package_rtaudio-docs() {
    pkgdesc+=" - documentation"

    mv -v $pkgname/* ${pkgdir}

    install -vDm 644 ${pkgbase}-${pkgver}/{README.md,ChangeLog,doc/release.txt} -t ${pkgdir}/usr/share/doc/${pkgbase}/
}
