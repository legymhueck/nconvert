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
sha256sums_x86_64=('e54276c9f5cdde8836d2732eae14d35e536b6315887ed71494f65f1e4a2f7c14')
sha256sums_i686=('5e8364bdc1fe61d2c37871e0591ddc2048ccf0cd8041846b433ef04f10280cba')

package() {
    install -dm755 "$pkgdir/opt/NConvert"
    cp -r "$srcdir"/NConvert/* "$pkgdir/opt/NConvert/"

    # drop stray build artefacts that sometimes ship in the tarball
    rm -f "$pkgdir/opt/NConvert"/PKGBUILD 2>/dev/null || true

    chmod 755 "$pkgdir/opt/NConvert/nconvert"

    install -dm755 "$pkgdir/usr/bin"
    ln -s /opt/NConvert/nconvert "$pkgdir/usr/bin/nconvert"

    install -Dm644 "$pkgdir/opt/NConvert/license.txt" \
        "$pkgdir/usr/share/licenses/$pkgname/license.txt" 2>/dev/null || true
}
