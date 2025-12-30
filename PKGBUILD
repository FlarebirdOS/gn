pkgname=gn
pkgver=0.2238.a84e399f
pkgrel=1
pkgdesc="Meta-build system that generates build files for Ninja"
arch=('x86_64')
url="https://gn.googlesource.com/gn/"
license=('BSD-3-Clause')
depends=('gcc-libs')
makedepends=(
    'clang'
    'git'
    'ninja'
    'python'
)
source=(git+ssh://git@github.com/ArthurSonzogni/gn.git#commit=a84e399f9999003472192286abc03d752c9cb1f0)
sha256sums=(209c34c157d181ba81b78c1780657474768fac6ac6b37311f3722c6d7ced5732)

prepare() {
    cd ${pkgname}

    echo 0.$(git rev-list --count initial-commit..).$(git rev-parse --short=8 HEAD)
}

build() {
    cd ${pkgname}

    ./build/gen.py

    ninja -C out
}

package() {
    cd ${pkgname}

    install -D out/gn ${pkgdir}/usr/bin/gn
    install -Dm644 -t ${pkgdir}/usr/share/doc/${pkgname} docs/*

    mkdir -p ${pkgdir}/usr/share/vim/vimfiles
    cp -r misc/vim/{autoload,ftdetect,ftplugin,syntax} \
        ${pkgdir}/usr/share/vim/vimfiles/
    install -Dm644 -t ${pkgdir}/usr/share/emacs/site-lisp misc/emacs/gn-mode.el

}
