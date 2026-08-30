# Maintainer: MicLeh <micleh at proton dot me>
pkgname=nconvert-bin
pkgver=7.300
pkgrel=1
pkgdesc="Command-line batch image converter/processor from XnView (precompiled binary)"
arch=('x86_64' 'i686')
url="https://www.xnview.com/en/nconvert/"
license=('LicenseRef-custom')
depends=('libwebp' 'gcc-libs' 'glibc')
options=('!strip')
source_x86_64=("https://download.xnview.com/NConvert-linux64.tgz")
source_i686=("https://download.xnview.com/NConvert-linux.tgz")
sha256sums_x86_64=('SKIP')
sha256sums_i686=('SKIP')

package() {
    install -dm755 "$pkgdir/opt/NConvert"
    cp -r "$srcdir"/* "$pkgdir/opt/NConvert/"

    # drop stray build artefacts that sometimes ship in the tarball
    rm -f "$pkgdir/opt/NConvert"/PKGBUILD 2>/dev/null || true

    chmod 755 "$pkgdir/opt/NConvert/nconvert"

    install -dm755 "$pkgdir/usr/bin"
    ln -s /opt/NConvert/nconvert "$pkgdir/usr/bin/nconvert"

    install -Dm644 "$pkgdir/opt/NConvert/license.txt" \
        "$pkgdir/usr/share/licenses/$pkgname/license.txt" 2>/dev/null || true
}
