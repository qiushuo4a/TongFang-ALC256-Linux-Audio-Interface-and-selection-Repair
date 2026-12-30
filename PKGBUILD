pkgname=tongfang-alc256-audio-fix
pkgver=1.0.0
pkgrel=2
pkgdesc='TongFang ALC256 headset, microphone, and headphone routing fix'
arch=('any')
license=('LGPL-2.1-or-later')
depends=('alsa-card-profiles')
source=()
backup=(
  'etc/alsa-card-profile/mixer/paths/analog-input-headphone-mic.conf'
  'etc/alsa-card-profile/mixer/paths/analog-input-headset-mic.conf'
  'etc/alsa-card-profile/mixer/paths/analog-input-internal-mic.conf'
  'etc/alsa-card-profile/mixer/paths/analog-input-mic.conf.common'
  'etc/alsa-card-profile/mixer/paths/analog-output.conf.common'
  'etc/alsa-card-profile/mixer/paths/analog-output-speaker.conf'
)
install=tongfang-alc256-audio-fix.install

check() {
  grep -q '^options snd-hda-intel model=headset-mode-no-hp-mic patch=tongfang-alc256-headset-mic.fw$' \
    "$startdir/files/modprobe/tongfang-alc256-audio.conf"
  grep -q '^0x19 0x01a1913c$' "$startdir/files/firmware/tongfang-alc256-headset-mic.fw"
  grep -A2 '^\[Jack Headphone\]' "$startdir/files/alsa/mixer/paths/analog-output-speaker.conf" \
    | grep -q 'state.plugged = unknown'
  ! grep -q '^\[Jack Headphone Mic\]' "$startdir/files/alsa/mixer/paths/analog-input-headphone-mic.conf"
  ! grep -q '^\[Jack Headphone Mic\]' "$startdir/files/alsa/mixer/paths/analog-input-headset-mic.conf"
  ! grep -q '^\[Jack Mic\]' "$startdir/files/alsa/mixer/paths/analog-input-internal-mic.conf"
  ! grep -q '^\[Jack Internal Mic Phantom\]' "$startdir/files/alsa/mixer/paths/analog-input-internal-mic.conf"
  test -s "$startdir/files/alsa/mixer/paths/analog-output.conf.common"
  test -s "$startdir/files/alsa/mixer/paths/analog-input-mic.conf.common"
}

package() {
  install -Dm644 "$startdir/files/modprobe/tongfang-alc256-audio.conf" \
    "$pkgdir/usr/lib/modprobe.d/tongfang-alc256-audio.conf"
  install -Dm644 "$startdir/files/firmware/tongfang-alc256-headset-mic.fw" \
    "$pkgdir/usr/lib/firmware/tongfang-alc256-headset-mic.fw"

  for path in \
    analog-input-headphone-mic.conf \
    analog-input-headset-mic.conf \
    analog-input-internal-mic.conf \
    analog-input-mic.conf.common \
    analog-output.conf.common \
    analog-output-speaker.conf; do
    install -Dm644 "$startdir/files/alsa/mixer/paths/$path" \
      "$pkgdir/etc/alsa-card-profile/mixer/paths/$path"
  done

  install -Dm644 "$startdir/README.md" \
    "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dm644 "$startdir/docs/ALC256-音频修复记录.md" \
    "$pkgdir/usr/share/doc/$pkgname/ALC256-repair-record.md"
  install -Dm644 "$startdir/docs/ALC256-最终方案.md" \
    "$pkgdir/usr/share/doc/$pkgname/ALC256-final-solution.md"
  install -Dm755 "$startdir/tools/tongfang-alc256-audio-fix-verify" \
    "$pkgdir/usr/bin/tongfang-alc256-audio-fix-verify"
  install -Dm644 "$startdir/licenses/LGPL-2.1-or-later.txt" \
    "$pkgdir/usr/share/licenses/$pkgname/LGPL-2.1-or-later.txt"
}
