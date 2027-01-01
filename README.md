# TongFang ALC256 音频修复包

面向同方 TongFang 笔记本（Subsystem ID `0x1d051272`，Realtek ALC256）的 Linux
音频修复工程，整理为 Arch Linux `pacman` 软件包。它同时修复**麦克风/耳麦输入**
和**扬声器与耳机独立输出**，并把已验证的配置放到 `/etc`、`/usr` 系统级目录。

## 主要问题、根源与处理

| 问题 | 根源 | 处理方法 | 预期结果 |
|---|---|---|---|
| 插入耳麦后 KDE 把内置扬声器标成不可用 | ACP 扬声器路径 `analog-output-speaker.conf` 中 `[Jack Headphone] state.plugged = no`，耳机插入后禁用扬声器端口 | 在 `/etc/alsa-card-profile/mixer/paths/analog-output-speaker.conf` 中将该状态改为 `unknown` | 插耳机或拔耳机后，扬声器仍可在 KDE 中手动选择 |
| 耳麦麦克风检测不到，或切换输入会关闭耳机输出 | 机器缺少 Realtek headset-mode 初始化；`dell-headset-multi` 在选“话筒”时会关闭 pin 0x21 的耳机输出 | 内核参数使用 `model=headset-mode-no-hp-mic`，固件 patch 将 codec `10ec:0256` 的 pin `0x19` 声明为 `0x01a1913c` 耳机麦克风；输入路径不引用共享插孔检测 | 专用 Mic“话筒”、耳麦“头挂麦克风”、内置“内部话筒”三路可用；切换输入时耳机输出保持可用 |
| KDE 只有一个“模拟立体声”输出，扬声器和耳机只能二选一 | 默认 ACP 只用一个 `front:%f` 播放 PCM，两个端口互斥；ALC256 实际有独立扬声器 DAC 0x02/引脚 0x14 与耳机 DAC 0x03/引脚 0x21 | 固件加入 `[hint] indep_hp = yes`，暴露独立耳机 PCM（设备 2 = `ALC256 Alt Analog`）；自定义 ACP profile 将 `hw:%f,0` 映射成“内置扬声器”、`hw:%f,2` 映射成“模拟耳机”两个 sinks | KDE 中同时出现扬声器和耳机两个输出设备，可同时播放；设备 0 为扬声器，设备 2 为耳机 |
| 自定义 profile 输入/输出端口消失、音量异常 | profile 中 `skip-probe = yes` 跳过 mixer path 探测，导致 `device.routes = 0`；自定义输出路径未控制共享 `Master`，旧低电平会叠加到两路输出 | 删除 `skip-probe`；两条独立输出路径固定 `Master = 0 dB`，分别只控制 `Speaker`/`Headphone`，并选择 `Independent HP=Enabled`、`Auto-Mute Mode=Disabled` | 两个 sink 各 1 个 route、输入 source 3 个 routes；输出音量档位恢复正常，输入路径保留 |
| 软件选了扬声器/耳机后仍跟随 KDE 默认设备，或固定输出无效 | `default`/`pipewire` ALSA 设备跟随 PipeWire 默认；固定 ALSA 设备需要显式目标。WirePlumber 会把显式目标恰好等于默认 sink 的流改成 follow-default，触发 `dont-fallback` 报 `defined target not found` | 增加系统级 ALSA PCM `tongfang_speakers`、`tongfang_headphones`，用 `object.path` 指向两个 sink；PipeWire client 规则设置 `node.dont-move=true`、`node.dont-fallback=true`、`node.follow-default-target=false` | 普通应用走 `default`/`pipewire` 时随 KDE 默认切换；显式选择固定别名时目标固定、不回落；OSU、ALSA、JACK/PipeWire 可分别使用 |
| 用户级配置遮盖 `/etc` 系统配置，旧实验文件继续生效 | ACP、WirePlumber、PipeWire、ALSA 都会优先读取 `~/.config` | 软件包安装系统级配置；提供 `tongfang-alc256-audio-fix-clean-user` 备份并清理本实验创建的用户级文件，并警告其余可能的覆盖 | 清理后系统级配置生效；未知用户文件不会被盲目删除 |
| 专业音频(Pro Audio)输出偏小、软件增益大时出现噪声 | Pro Audio 绕过 ACP 音量路径，靠软件增益；超过 100% 后放大底噪/削波 | 不作为最终方案；使用自定义双输出 profile | 普通 profile 输出正常；Pro Audio 仅作诊断保留 |

## 最终音频架构

```text
ALC256 codec
  DAC 0x02 -> pin 0x14 -> 内置扬声器 -> ALSA PCM hw:0,0
  DAC 0x03 -> pin 0x21 -> 3.5mm 耳机 -> ALSA PCM hw:0,2 (indep_hp=yes)
                                      |
                                      +-- 输入 ADC/混音器 0x08/0x23
                                          内部话筒 0x12
                                          头挂麦克风 0x19
                                          话筒 0x1a

PipeWire custom ACP profile: 独立扬声器 + 耳机 + 模拟输入
  alsa_output.pci-0000_00_1f.3.analog-stereo-speaker
  alsa_output.pci-0000_00_1f.3.analog-stereo-headphones
  alsa_input.pci-0000_00_1f.3.analog-stereo-input (3 个输入 routes)
```

- KDE/普通应用的默认输出跟随 PipeWire 默认 sink；切换默认设备时，已连接的默认流跟随变化。
- ALSA `default` / `pipewire` 是默认跟随入口，不重绑到特定物理输出。
- `aplay -D tongfang_speakers` / `tongfang_headphones` 是固定输出别名，分别绑定两个
  sink 的 `object.path`。
- Helvum / qpwgraph 可以看到两个 sink 的输入端口进行手动搭线；JACK/PipeWire 图也能看到
  两个物理输出及 MPV、pavucontrol 等图源。
- 输入侧保留三路可切换麦克风；专用 Mic 口和耳麦口的插拔状态按硬件检测动态显示，
  内置话筒固定可用。每个输入端口在 WirePlumber 中有独立保存的音量。
- 固定输出别名只在“独立扬声器 + 耳机 + 模拟输入”profile 下有效；切换到 Pro Audio 时
  目标 sink 不存在，流不会回落到默认设备。

## 软件包内容

系统级安装路径：

```text
/usr/lib/modprobe.d/tongfang-alc256-audio.conf
/usr/lib/firmware/tongfang-alc256-headset-mic.fw
/etc/alsa-card-profile/mixer/profile-sets/tongfang-alc256-independent.conf
/etc/alsa-card-profile/mixer/paths/analog-input-headphone-mic.conf
/etc/alsa-card-profile/mixer/paths/analog-input-headset-mic.conf
/etc/alsa-card-profile/mixer/paths/analog-input-internal-mic.conf
/etc/alsa-card-profile/mixer/paths/analog-input-mic.conf.common
/etc/alsa-card-profile/mixer/paths/analog-output.conf.common
/etc/alsa-card-profile/mixer/paths/analog-output-speaker.conf
/etc/alsa-card-profile/mixer/paths/analog-output-speaker-independent.conf
/etc/alsa-card-profile/mixer/paths/analog-output-headphones-independent.conf
/etc/wireplumber/wireplumber.conf.d/90-tongfang-alc256-profile.conf
/etc/pipewire/client.conf.d/91-tongfang-alc256-fixed-pcms.conf
/etc/alsa/conf.d/90-tongfang-alc256-outputs.conf
/usr/bin/tongfang-alc256-audio-fix-verify
/usr/bin/tongfang-alc256-audio-fix-clean-user
/usr/share/doc/tongfang-alc256-audio-fix/README.md
/usr/share/doc/tongfang-alc256-audio-fix/ALC256-final-solution.md
/usr/share/doc/tongfang-alc256-audio-fix/ALC256-repair-record.md
/usr/share/doc/tongfang-alc256-audio-fix/ALC256-independent-output-experiment.md
/usr/share/licenses/tongfang-alc256-audio-fix/LICENSE
```

源码目录中对应文件位于 `files/modprobe/`、`files/firmware/`、`files/alsa/`、
`files/wireplumber/`、`files/pipewire/`；历史实验记录保留在 `docs/`。

## 构建、安装与清理

依赖 Arch 的 `alsa-card-profiles`、`pipewire`、`pipewire-pulse`、`pipewire-alsa`、
`wireplumber`。

```bash
cd /storage/项目/TongFangAudioFix
makepkg -f
sudo pacman -U ./tongfang-alc256-audio-fix-2.0.0-1-any.pkg.tar.zst
```

如果机器以前运行过用户级实验配置，安装后先用普通桌面用户清理用户级覆盖：

```bash
tongfang-alc256-audio-fix-clean-user --dry-run   # 先预览将备份/删除哪些文件
tongfang-alc256-audio-fix-clean-user
```

清理脚本只会处理本实验创建的文件（按首行标记识别），删除前备份到
`~/.config/tongfang-alc256-audio-fix-backup-YYYYMMDD-HHMMSS/`。它不会盲目删除其它
用户配置；剩余可能覆盖系统配置的 `~/.config/alsa-card-profile`、WirePlumber/PipeWire
文件或 `~/.asoundrc` 会列出供人工确认。

如果存在旧的内核 modprobe 干扰文件（例如 `/etc/modprobe.d/tongfang-mic-fix.conf`）：

```bash
sudo tongfang-alc256-audio-fix-clean-user --system
# 若上面的命令移除了 modprobe 文件，需要重建 initramfs：
sudo mkinitcpio -P
```

**重启系统**以加载带 `indep_hp=yes` 的 HDA firmware patch 和系统级 WirePlumber/PipeWire
配置。包不会自动重启服务或系统。

## 预期结果与验证

重启后运行：

```bash
tongfang-alc256-audio-fix-verify
```

核心检查：

```bash
wpctl status
pactl list sinks
pactl list sources
aplay -L | grep -A1 -E '^tongfang_|^pipewire$|^default$'
```

预期：

- KDE 声音设置中有“独立扬声器 + 耳机 + 模拟输入”profile，输出列表出现“内置扬声器”和
  “模拟耳机”两个 sinks；输入 source 有“内部话筒”“话筒”“头挂麦克风”三个 routes。
- 物理双路测试：设备 0 从扬声器输出、设备 2 从耳机输出，可同时播放、可独立静音/调音。
- 在 KDE 中将默认输出在扬声器和耳机之间切换，普通应用的默认流跟随切换；选择
  `tongfang_speakers` / `tongfang_headphones` 固定别名的应用不跟随默认变化，且不会回落到
  另一路。
- Audacity 的 PipeWire/JACK、OBS、OSU 可分别看到并使用对应源/输出；Helvum/qpwgraph 可对
  两个输出搭线；JACK 图中可见 MPV/pavucontrol 等图源。
- 专用 Mic 插拔能动态显示/隐藏“话筒”；耳麦口使用“头挂麦克风”；内置麦克风始终可用。
  头挂麦克风 100% 已到硬件最大增益，内置麦克风日常建议约 50–60% 避免最高 Boost 档过载。
- 重启后 `/usr/lib/firmware/tongfang-alc256-headset-mic.fw` 中的 `indep_hp = yes` 自动生效，
  `/proc/asound/pcm` 有 `ALC256 Alt Analog` 播放设备，KDE 仍能显示两个独立输出。

## 故障排查与回退

```bash
# 检查用户级覆盖是否还在、包文件是否完整
tongfang-alc256-audio-fix-verify

# 查看内核 patch/fixup 是否加载
journalctl -k -b | grep -Ei 'tongfang|indep_hp|picked fixup|autoconfig for ALC256'
cat /sys/class/sound/hwC0D0/hints
grep '^00-' /proc/asound/pcm
```

如果重启后没有 `ALC256 Alt Analog`，确认旧 `/etc/modprobe.d/tongfang-mic-fix.conf` 已清理并
重新执行 `sudo mkinitcpio -P` 后重启；如果 KDE 仍有用户级配置覆盖，先运行
`tongfang-alc256-audio-fix-clean-user`。不要把用户级实验文件与系统包混用。

回退：

```bash
sudo pacman -R tongfang-alc256-audio-fix
# 若有旧内核配置文件被清理脚本备份，可从 /var/backups/tongfang-alc256-audio-fix-* 恢复
sudo mkinitcpio -P
```

用户级清理脚本的备份目录位于 `~/.config/tongfang-alc256-audio-fix-backup-*`，需要恢复时从其中
取回对应文件即可。

## 目录说明

```text
PKGBUILD
LICENSE
files/modprobe/tongfang-alc256-audio.conf
files/firmware/tongfang-alc256-headset-mic.fw
files/alsa/mixer/profile-sets/tongfang-alc256-independent.conf
files/alsa/mixer/paths/*.conf
files/wireplumber/wireplumber.conf.d/90-tongfang-alc256-profile.conf
files/pipewire/client.conf.d/91-tongfang-alc256-fixed-pcms.conf
files/alsa/conf.d/90-tongfang-alc256-outputs.conf
tools/tongfang-alc256-audio-fix-verify
tools/tongfang-alc256-audio-fix-clean-user
docs/ALC256-最终方案.md
docs/ALC256-音频修复记录.md
docs/ALC256-独立输出试验.md
```

`docs/ALC256-音频修复记录.md` 和 `docs/ALC256-独立输出试验.md` 是开发过程的维修/实验记录，
最终部署以本文件和软件包中的系统配置为准。
