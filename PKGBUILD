pkgname=tongfang-alc256-audio-fix
pkgver=2.0.0
pkgrel=1
pkgdesc='TongFang ALC256 microphone, headset, and independent speaker/headphone output fix'
arch=('any')
license=('LGPL-2.1-or-later')
depends=('alsa-card-profiles' 'pipewire' 'pipewire-pulse' 'pipewire-alsa' 'wireplumber')
source=()
backup=(
  'etc/alsa-card-profile/mixer/profile-sets/tongfang-alc256-independent.conf'
  'etc/alsa-card-profile/mixer/paths/analog-input-headphone-mic.conf'
  'etc/alsa-card-profile/mixer/paths/analog-input-headset-mic.conf'
  'etc/alsa-card-profile/mixer/paths/analog-input-internal-mic.conf'
  'etc/alsa-card-profile/mixer/paths/analog-input-mic.conf.common'
  'etc/alsa-card-profile/mixer/paths/analog-output.conf.common'
  'etc/alsa-card-profile/mixer/paths/analog-output-speaker.conf'
  'etc/alsa-card-profile/mixer/paths/analog-output-speaker-independent.conf'
  'etc/alsa-card-profile/mixer/paths/analog-output-headphones-independent.conf'
  'etc/wireplumber/wireplumber.conf.d/90-tongfang-alc256-profile.conf'
  'etc/pipewire/client.conf.d/91-tongfang-alc256-fixed-pcms.conf'
  'etc/alsa/conf.d/90-tongfang-alc256-outputs.conf'
)
install=tongfang-alc256-audio-fix.install

check() {
  local fw="$startdir/files/firmware/tongfang-alc256-headset-mic.fw"
  local profile="$startdir/files/alsa/mixer/profile-sets/tongfang-alc256-independent.conf"
  local wp="$startdir/files/wireplumber/wireplumber.conf.d/90-tongfang-alc256-profile.conf"
  local pw="$startdir/files/pipewire/client.conf.d/91-tongfang-alc256-fixed-pcms.conf"
  local alsa="$startdir/files/alsa/conf.d/90-tongfang-alc256-outputs.conf"

  grep -q '^options snd-hda-intel model=headset-mode-no-hp-mic patch=tongfang-alc256-headset-mic.fw$' \
    "$startdir/files/modprobe/tongfang-alc256-audio.conf"
  grep -q '^0x19 0x01a1913c$' "$fw"
  grep -q '^indep_hp = yes$' "$fw"

  grep -q '^device-strings = hw:%f,0$' "$profile"
  grep -q '^device-strings = hw:%f,2$' "$profile"
  grep -q 'paths-output = analog-output-speaker-independent' "$profile"
  grep -q 'paths-output = analog-output-headphones-independent' "$profile"
  ! grep -q '^skip-probe' "$profile"

  grep -q '^state.plugged = unknown$' "$startdir/files/alsa/mixer/paths/analog-output-speaker.conf"
  ! grep -q '^\[Jack Headphone Mic\]' "$startdir/files/alsa/mixer/paths/analog-input-headphone-mic.conf"
  ! grep -q '^\[Jack Headphone Mic\]' "$startdir/files/alsa/mixer/paths/analog-input-headset-mic.conf"
  ! grep -q '^\[Jack Mic\]' "$startdir/files/alsa/mixer/paths/analog-input-internal-mic.conf"
  test -s "$startdir/files/alsa/mixer/paths/analog-output.conf.common"
  test -s "$startdir/files/alsa/mixer/paths/analog-input-mic.conf.common"
  grep -q '^volume = zero$' "$startdir/files/alsa/mixer/paths/analog-output-speaker-independent.conf"
  grep -q '^volume = zero$' "$startdir/files/alsa/mixer/paths/analog-output-headphones-independent.conf"
  grep -q '^\[Option Independent HP:Enabled\]$' "$startdir/files/alsa/mixer/paths/analog-output-speaker-independent.conf"
  grep -q '^\[Option Auto-Mute Mode:Disabled\]$' "$startdir/files/alsa/mixer/paths/analog-output-headphones-independent.conf"

  grep -q 'device.profile-set = "tongfang-alc256-independent.conf"' "$wp"
  grep -q 'device.profile = "output:analog-stereo-speaker+output:analog-stereo-headphones+input:analog-stereo-input"' "$wp"
  grep -q 'target.object = "alsa:acp:PCH:0:playback"' "$pw"
  grep -q 'target.object = "alsa:acp:PCH:1:playback"' "$pw"
  grep -q 'node.dont-move = true' "$pw"
  grep -q 'node.dont-fallback = true' "$pw"
  grep -q 'playback_node "alsa:acp:PCH:0:playback"' "$alsa"
  grep -q 'playback_node "alsa:acp:PCH:1:playback"' "$alsa"
  ! grep -qE '^[[:space:]]*pcm\.!default' "$alsa"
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
    analog-output-speaker.conf \
    analog-output-speaker-independent.conf \
    analog-output-headphones-independent.conf; do
    install -Dm644 "$startdir/files/alsa/mixer/paths/$path" \
      "$pkgdir/etc/alsa-card-profile/mixer/paths/$path"
  done
  install -Dm644 "$startdir/files/alsa/mixer/profile-sets/tongfang-alc256-independent.conf" \
    "$pkgdir/etc/alsa-card-profile/mixer/profile-sets/tongfang-alc256-independent.conf"
  install -Dm644 "$startdir/files/wireplumber/wireplumber.conf.d/90-tongfang-alc256-profile.conf" \
    "$pkgdir/etc/wireplumber/wireplumber.conf.d/90-tongfang-alc256-profile.conf"
  install -Dm644 "$startdir/files/pipewire/client.conf.d/91-tongfang-alc256-fixed-pcms.conf" \
    "$pkgdir/etc/pipewire/client.conf.d/91-tongfang-alc256-fixed-pcms.conf"
  install -Dm644 "$startdir/files/alsa/conf.d/90-tongfang-alc256-outputs.conf" \
    "$pkgdir/etc/alsa/conf.d/90-tongfang-alc256-outputs.conf"

  install -Dm644 "$startdir/README.md" \
    "$pkgdir/usr/share/doc/$pkgname/README.md"
  install -Dm644 "$startdir/docs/ALC256-最终方案.md" \
    "$pkgdir/usr/share/doc/$pkgname/ALC256-final-solution.md"
  install -Dm644 "$startdir/docs/ALC256-音频修复记录.md" \
    "$pkgdir/usr/share/doc/$pkgname/ALC256-repair-record.md"
  install -Dm644 "$startdir/docs/ALC256-独立输出试验.md" \
    "$pkgdir/usr/share/doc/$pkgname/ALC256-independent-output-experiment.md"
  install -Dm755 "$startdir/tools/tongfang-alc256-audio-fix-verify" \
    "$pkgdir/usr/bin/tongfang-alc256-audio-fix-verify"
  install -Dm755 "$startdir/tools/tongfang-alc256-audio-fix-clean-user" \
    "$pkgdir/usr/bin/tongfang-alc256-audio-fix-clean-user"
  install -Dm644 "$startdir/LICENSE" \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
