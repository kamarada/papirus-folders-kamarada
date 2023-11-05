# Maintainer: Mark Wagie <mark at manjaro dot org>

pkgname=papirus-folders
pkgver=1.13.0
pkgrel=1
pkgdesc="Allows changing the color of folders in Papirus icon theme and its forks"
arch=('any')
url="https://github.com/PapirusDevelopmentTeam/papirus-folders"
license=('MIT')
depends=('bash' 'papirus-icon-theme')
source=("$pkgname-$pkgver.tar.gz::$url/archive/v$pkgver.tar.gz"
        "$pkgname.hook")
sha256sums=('a1a80aa8fe2d9cb5c9d56b8f3beef8eb98fffa36870c7c7a37e355831b833ced'
            'b6f52cab4c7a42e85b7e3cc0160bb9cf060aed20ab78ee2135a3f18dcaf6e92c')

package() {
  cd "$pkgname-$pkgver"
  make ZSHCOMPDIR="/usr/share/zsh/site-functions" DESTDIR="$pkgdir" install

  install -Dm644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname"
  install -Dm644 "$srcdir/$pkgname.hook" -t "$pkgdir/usr/share/libalpm/hooks"
}
