# TongFang ALC256 音频修复包

这是针对同方 TongFang 笔记本（Subsystem ID `0x1d051272`，Realtek ALC256）
的可维护归档工程。它把本次已经在本机实测通过的 Linux 音频修复整理成一个
Arch Linux `pacman` 软件包，并保留原始维修记录。

## 已解决的问题

1. 插入混合耳麦口后，KDE 仍可选择内置扬声器。
2. 耳机上的麦克风重新出现在 KDE 输入列表中。
3. 普通麦克风插入专用麦克风口时，仍可同时从混合耳麦口播放声音。
4. 在“内部话筒”“话筒”“头挂麦克风”之间切换时，耳机输出不会被内核关闭。
5. FM 耳机接专用麦克风口时可以录音；实测输入音量约 40%–50% 比较合适。

## 最终技术方案

### 内核 / HDA

`/usr/lib/modprobe.d/tongfang-alc256-audio.conf`：

```ini
options snd-hda-intel model=headset-mode-no-hp-mic patch=tongfang-alc256-headset-mic.fw
```

`/usr/lib/firmware/tongfang-alc256-headset-mic.fw` 将 ALC256 Codec `0x10ec0256`、子系统
`0x1d051272` 的 pin `0x19` 声明为耳机麦克风：

```text
[codec]
0x10ec0256 0x1d051272 0

[model]
headset-mode-no-hp-mic

[pincfg]
0x19 0x01a1913c
```

这里使用 `headset-mode-no-hp-mic` 是关键：旧的 `dell-headset-multi` 在选择
“话筒”（0x1a）时会进入 Realtek `ALC_HEADSET_MODE_MIC`，把耳机输出 pin 0x21
关闭；新方案保留专用 Mic 输入，同时让 pin 0x21 保持 `OUT HP`。

### ACP 路径

包中将以下文件安装到 `/etc/alsa-card-profile/mixer/paths/`：

- `analog-output-speaker.conf`：把耳机插入时扬声器的 `state.plugged` 从 `no`
  改为 `unknown`，因此扬声器仍可手动选择。
- `analog-input-headphone-mic.conf`、`analog-input-headset-mic.conf`：不再让
  输入路径独占共享耳机插孔检测，避免输入切换破坏输出状态。
- `analog-input-internal-mic.conf`：固定内置麦克风不再被外部插孔状态隐藏。
- `analog-output.conf.common`、`analog-input-mic.conf.common`：为相对路径
  `.include` 提供公共文件，避免出现垃圾“模拟输出”端口。

## 构建与安装

在 Arch Linux 上（包依赖 `alsa-card-profiles`）：

```bash
makepkg -f
sudo pacman -U ./tongfang-alc256-audio-fix-1.0.0-1-any.pkg.tar.zst
```

安装脚本不会自动重启音频服务，也不会自动重启电脑。审阅完配置后执行：

```bash
systemctl --user restart wireplumber pipewire pipewire-pulse
```

或直接重启系统。

如果本机还有旧的 `/etc/modprobe.d/tongfang-mic-fix.conf`，必须先备份并删除，
否则它可能覆盖或叠加包中的 modprobe 配置：

```bash
sudo cp -a /etc/modprobe.d/tongfang-mic-fix.conf \
  /root/tongfang-mic-fix.conf.before-tongfang-alc256-audio-fix
sudo rm -f /etc/modprobe.d/tongfang-mic-fix.conf
sudo mkinitcpio -P
```

如果 `~/.config/alsa-card-profile` 仍存在，它的优先级高于 `/etc`。确认要使用
包内路径后再手动迁移它：

```bash
mv ~/.config/alsa-card-profile \
   ~/.config/alsa-card-profile.before-tongfang-alc256-audio-fix
systemctl --user restart wireplumber pipewire pipewire-pulse
```

安装后可以运行：

```bash
tongfang-alc256-audio-fix-verify
```

检查包管理的文件是否存在。

## 关于用户级配置优先级

PipeWire ACP 的查找顺序中，`~/.config/alsa-card-profile/mixer/paths/` 优先于
`/etc/alsa-card-profile/mixer/paths/`。本机修复过程中已经存在一份用户级配置，
所以安装包后它仍会覆盖包中的 `/etc` 文件。

如果要完全切换到 pacman 管理的 `/etc` 版本，请先检查用户目录内容，然后备份
并移走用户级目录：

```bash
mv ~/.config/alsa-card-profile \
   ~/.config/alsa-card-profile.before-tongfang-alc256-audio-fix
systemctl --user restart wireplumber pipewire pipewire-pulse
```

如果你希望继续保留用户级实验配置，不要移动它；此时包仍然可以作为系统级归档，
但修改 `/etc` 后不会覆盖用户目录中的同名文件。

## 回退

### 回退整个软件包

```bash
sudo pacman -R tongfang-alc256-audio-fix
```

若 pacman 生成 `.pacsave`，请按需要恢复，然后重启或重载用户音频服务。

### 回退到旧的 `dell-headset-multi`

本工程不把旧 quirk 作为当前安装配置，但历史备份在本机曾使用：

```ini
options snd-hda-intel model=dell-headset-multi
```

若要手动实验旧方案，应同时移除 `patch=tongfang-alc256-headset-mic.fw`，并重启；旧方案的
已知问题是选择“话筒”会关闭混合耳麦口耳机输出。

## 目录说明

```text
PKGBUILD
tongfang-alc256-audio-fix.install
files/modprobe/tongfang-alc256-audio.conf
files/firmware/tongfang-alc256-headset-mic.fw
files/alsa/mixer/paths/*.conf
tools/tongfang-alc256-audio-fix-verify
docs/ALC256-音频修复记录.md       # 原始维修记录
docs/ALC256-最终方案.md            # 当前最终方案说明
```

## 验证依据

重启后内核日志应包含：

```text
Applying patch firmware 'tongfang-alc256-headset-mic.fw'
picked fixup headset-mode-no-hp-mic (model specified)
```

Codec 状态中应看到：

```text
0x19 Pin-ctls: 0x24: IN VREF_80
0x1a Pin-ctls: 0x24: IN VREF_80
0x21 Pin-ctls: 0xc0: OUT HP
```

## Git

本目录是独立工程，已初始化为 Git 仓库。建议首次同步前检查：

```bash
git status
git add .
git commit -m 'Archive TongFang ALC256 audio repair'
```

构建生成的 `pkg/`、`src/`、`*.pkg.tar.zst` 等文件已加入 `.gitignore`，避免把
本地构建产物和缓存误提交。
