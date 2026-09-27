# Maintainer: Petar Margetić

pkgname=cvb
pkgver=0.3.1
pkgrel=1
pkgdesc='Capture, View, Bridge — terminal-to-LLM exchange utility'
arch=('x86_64')
url='https://github.com/Mel34/cvb'
license=('GPL-3.0-or-later')
depends=('bash' 'wl-clipboard')
optdepends=('libcanberra: play desktop sound-theme events')
makedepends=('cargo' 'libcanberra')
install=cvb.install
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/$pkgver.tar.gz")
sha256sums=('a75958a6564c432493fb1d3d5711d08c49fc4433a8ca57098963a2c8413f4e7c')

build() {
    cd "$pkgname-$pkgver"
    cargo build --release --locked
}

package() {
    cd "$pkgname-$pkgver"

    install -Dm755 target/release/cvb "$pkgdir/usr/bin/cvb"
    install -Dm644 io.github.mel34.cvb.desktop \
        "$pkgdir/usr/share/applications/io.github.mel34.cvb.desktop"
    install -Dm644 data/cvb.bash \
        "$pkgdir/usr/share/cvb/cvb.bash"
    install -Dm644 README.md \
        "$pkgdir/usr/share/doc/cvb/README.md"
    install -Dm644 cvb.1 \
        "$pkgdir/usr/share/man/man1/cvb.1"
}
