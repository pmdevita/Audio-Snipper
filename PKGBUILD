pkgname=audio-snipper
pkgver=0.1.1
pkgrel=1
pkgdesc="Record a snippet of system audio with Pipewire and FFmpeg"
depends=("ffmpeg" "pipewire" "xclip")
provides=("audio-snipper")
arch=(any)

package() {
  install -D -m 0755 -t "${pkgdir}/usr/bin" "${srcdir}/audio-snipper"
}
