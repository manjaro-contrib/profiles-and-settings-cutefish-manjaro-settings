# Maintainer: Philip Müller <philm@manjaro.org>

pkgname=cutefish-manjaro-settings
pkgver=0.1
pkgrel=1
pkgdesc="Settings for Cutefish"
arch=(any)
url='https://manjaro.org'
license=(GPL)
install=cutefish-manjaro-settings.install
depends=(systemd)
source=(dock_pinned.conf
        manjaro-tweaks.service
        manjaro-tweaks.sh)
sha256sums=('84e60b395176b818dd94f4701d878d0177759bdf4c18f430566ebff1a21ac43f'
            '6271de46900b7b5fc378a08119fcf91d79db3cf0818c0cbbc547d46d279979af'
            '2498953dfe6c136e4ca7b4e613c86feb0048c21e5a40b79596614fcebcb376b9')

package() {
  install -Dm644 $srcdir/dock_pinned.conf -t $pkgdir/etc/skel/.config/cutefishos/
  install -Dm644 $srcdir/manjaro-tweaks.service -t $pkgdir/etc/systemd/system/
  install -Dm755 $srcdir/manjaro-tweaks.sh -t $pkgdir/usr/bin/
}
