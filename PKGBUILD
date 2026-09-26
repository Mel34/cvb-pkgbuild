# Maintainer: Petar Margetić

pkgname=cvb
pkgver=0.2.0
pkgrel=1
pkgdesc='Capture, View, Bridge — terminal-to-LLM exchange utility'
arch=('x86_64')
url='https://github.com/Mel34/cvb'
license=('GPL-3.0-or-later')
depends=('bash' 'wl-clipboard')
makedepends=('cargo')
install=cvb.install
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/$pkgver.tar.gz")
sha256sums=('4b1af19d6be9c495d07d92ac333cdeec4e99231d9a16b7ac664fd9ae9fd227ef')

build() {
    cd "$pkgname-$pkgver"
    cargo build --release --locked
}

package() {
    cd "$pkgname-$pkgver"

    install -Dm755 target/release/cvb "$pkgdir/usr/bin/cvb"
    install -Dm644 data/cvb.bash "$pkgdir/usr/share/cvb/cvb.bash"
    install -Dm644 README.md "$pkgdir/usr/share/doc/cvb/README.md"
    install -Dm644 cvb.1 "$pkgdir/usr/share/man/man1/cvb.1"
}
