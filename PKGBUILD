# Maintainer: Miquel Rosell <miquelroselltarrago@gmail.com>

pkgname=blenderfetch
pkgver=1.1.0
pkgrel=1
pkgdesc="Interactive downloader and installer for Blender daily builds"
arch=('any')
url="https://github.com/miquelrosell99/blenderfetch"
license=('AGPL-3.0-or-later')
depends=('bash' 'curl' 'tar' 'coreutils')
makedepends=('git')
optdepends=('fzf: fuzzy build selection'
            'axel: parallel downloads')
source=("${pkgname}-${pkgver}::git+https://github.com/miquelrosell99/blenderfetch.git#tag=v${pkgver}")
sha256sums=('SKIP')

pkgver() {
    cd "${pkgname}-${pkgver}"
    git describe --tags | sed 's/^v//'
}

package() {
    cd "${pkgname}-${pkgver}"
    install -Dm755 blenderfetch "$pkgdir/usr/bin/blenderfetch"
    install -Dm644 README.md "$pkgdir/usr/share/doc/$pkgname/README.md"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
