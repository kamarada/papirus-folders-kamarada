# Maintainer: Mark Wagie <mark@manjaro.org>

pkgname=papirus-folders
pkgver=1.12.1
pkgrel=1
pkgdesc="Allows changing the color of folders in Papirus icon theme and its forks"
arch=('any')
url="https://github.com/PapirusDevelopmentTeam/papirus-folders"
license=('MIT')
depends=('bash' 'papirus-icon-theme')
source=("$pkgname-$pkgver.tar.gz::$url/archive/v$pkgver.tar.gz"
        "$pkgname.hook")
sha256sums=('e0079af92ffc1b16eebd0f182d740e85aa2e34450cf0f191c229a568fcc5bee0'
            'b6f52cab4c7a42e85b7e3cc0160bb9cf060aed20ab78ee2135a3f18dcaf6e92c')

package() {
  cd "$pkgname-$pkgver"
  make ZSHCOMPDIR="/usr/share/zsh/site-functions" DESTDIR="$pkgdir" install

  install -Dm644 LICENSE -t "$pkgdir/usr/share/licenses/$pkgname"
  install -Dm644 "$srcdir/$pkgname.hook" -t "$pkgdir/usr/share/libalpm/hooks"
}
