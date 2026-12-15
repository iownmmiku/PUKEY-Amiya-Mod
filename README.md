# 阿米娅替换 Mod：PUKEY GODDESS SHOT TRICK

[English](#english)

把《PUKEY GODDESS SHOT TRICK（酒鬼女神的酒诡）》里的女神替换成《明日方舟》的阿米娅，穿默认服装。

- 当前版本：**v1.0**
- 适用游戏：Steam 版，build 27263398
- 下载：[Releases 页面](https://github.com/iownmmiku/PUKEY-Amiya-Mod/releases/latest) 里的 `AmiyaMod_v1.0.zip`（约 317 MB）
- Nexus Mods 页面：[Amiya (Arknights) - Goddess Replacer](https://www.nexusmods.com/drunkengoddessreflux/mods/65)

## 替换内容

- 酒馆里女神的全部动作视频：待机、对话、干杯、喝酒、呕吐、胜负、出牌等
- 吧台全身立绘和对话口型
- 简体中文开场动画
- 技能演出和剧情动画
- 剧情 CG、结局 CG 和结局列表缩略图
- 带有女神形象的技能卡（3 种，每种 4 级）、祭坛人偶和人偶道具图标

画面里没有女神的部分保持原样，比如玩家的手、门、走廊和场景。

### 没有包含

- **语音**：仍是原版女神的声音
- **文字**：对话和角色名没有修改
- **开场动画**：只替换了简体中文版，日文和英文版仍是原版

## 使用说明

### 安装

1. 从 [Releases](https://github.com/iownmmiku/PUKEY-Amiya-Mod/releases/latest) 下载 `AmiyaMod_v1.0.zip`，解压。
2. 打开游戏目录：在 Steam 库里右键游戏，选 **管理 → 浏览本地文件**。
3. 依次进入 `PUKEY_GODDESS_SHOT_TRICK\Content\Paks\`。
   这个文件夹里应该能看到 `PUKEY_GODDESS_SHOT_TRICK-Windows.pak` 等原版文件。
4. 把解压出来的 `~mods` 文件夹整个复制进去。如果已经有 `~mods` 文件夹，就把里面的三个文件放进去。

放好后的结构：

```
PUKEY_GODDESS_SHOT_TRICK\
└─ PUKEY_GODDESS_SHOT_TRICK\
   └─ Content\
      └─ Paks\
         ├─ PUKEY_GODDESS_SHOT_TRICK-Windows.pak   （原版，不要动）
         ├─ ……
         └─ ~mods\
            ├─ AmiyaV3_P.pak
            ├─ AmiyaV3_P.utoc
            └─ AmiyaV3_P.ucas
```

5. 启动游戏。开场动画和酒馆里的女神变成阿米娅，就说明装好了。

注意：
- 三个文件必须放在一起，不要改名。
- 不要覆盖或删除原版的任何文件。

### 卸载

删除 `~mods` 文件夹里的 `AmiyaV3_P.pak`、`AmiyaV3_P.utoc`、`AmiyaV3_P.ucas` 三个文件。

### 检查文件是否完整

压缩包里的 `SHA256SUMS.txt` 列出了三个文件的 SHA-256。在 PowerShell 里运行：

```powershell
Get-FileHash .\AmiyaV3_P.pak, .\AmiyaV3_P.utoc, .\AmiyaV3_P.ucas
```

把结果和 `SHA256SUMS.txt` 对照，三个都相同就说明文件完整。

### 常见问题

**装了没有变化**
- 确认三个文件在 `Content\Paks\~mods\` 里，不是游戏根目录，也不是多套了一层文件夹。
- 确认三个文件都在，名字没有改。

**开场动画还是原版**
- 只替换了简体中文版的开场动画。请把游戏语言设成简体中文。

**游戏更新后画面错乱或闪退**
- 本 mod 基于 build 27263398 制作，游戏更新后可能不兼容。请先卸载，等待 mod 更新。

**和其他 mod 一起用**
- 会和其他替换女神的 mod 冲突，请只保留一个。

## 内容提示

包含原作中的饮酒、醉酒、呕吐和血腥画面。

## 关于 AI

本 mod 的图像由 AI 图像模型生成和重绘，并经人工逐张审查。

## 版权与声明

- 阿米娅及《明日方舟》相关内容的版权归鹰角网络（Hypergryph）所有。
- PUKEY GODDESS SHOT TRICK 及其素材的版权归原开发商和发行商所有。
- 本 mod 是免费的非官方同人作品，与以上各方无关。禁止商用和售卖。
- 如有权利方要求，将立即下架。

---

## English

Replaces the goddess in PUKEY GODDESS SHOT TRICK with Amiya from Arknights, in her default outfit.

- Version: **v1.0**
- Game: Steam, build 27263398
- Download: `AmiyaMod_v1.0.zip` (about 317 MB) on the [Releases page](https://github.com/iownmmiku/PUKEY-Amiya-Mod/releases/latest)
- Nexus Mods page: [Amiya (Arknights) - Goddess Replacer](https://www.nexusmods.com/drunkengoddessreflux/mods/65)

### What is replaced

- All of the goddess's bar videos: idle, talk, cheers, drinking, vomiting, win/lose, card play, etc.
- The full-body bar sprite and the lip-sync mouth textures
- The Simplified Chinese opening movie
- Skill and story movies
- Story CGs, ending CGs and ending-list thumbnails
- Skill cards showing the goddess (3 cards x 4 levels), the altar doll and its item icon

Shots without the goddess are left as they are: the player's hands, doors, corridors and backgrounds.

**Not included:** voice (the original voice is kept), text (dialogue and names are unchanged), and the Japanese and English opening movies.

### Install

1. Download `AmiyaMod_v1.0.zip` from [Releases](https://github.com/iownmmiku/PUKEY-Amiya-Mod/releases/latest) and extract it.
2. In your Steam library, right-click the game and choose **Manage > Browse local files**.
3. Go to `PUKEY_GODDESS_SHOT_TRICK\Content\Paks\`. The original `PUKEY_GODDESS_SHOT_TRICK-Windows.pak` should be in this folder.
4. Copy the extracted `~mods` folder into it. If `~mods` already exists, put the three files inside it.
5. Start the game. If the opening movie and the bar show Amiya, the mod is working.

Keep the three files together, do not rename them, and do not overwrite or delete any original game files.

### Uninstall

Delete `AmiyaV3_P.pak`, `AmiyaV3_P.utoc` and `AmiyaV3_P.ucas` from the `~mods` folder.

### Check the files

`SHA256SUMS.txt` in the archive lists the SHA-256 of the three files. In PowerShell, run:

```powershell
Get-FileHash .\AmiyaV3_P.pak, .\AmiyaV3_P.utoc, .\AmiyaV3_P.ucas
```

and compare the results.

### Troubleshooting

- **No change in game:** make sure the three files are directly in `Content\Paks\~mods\`, not in the game root or an extra subfolder, and that none was renamed.
- **The opening movie is unchanged:** only the Simplified Chinese opening is replaced. Set the game language to Simplified Chinese.
- **Glitches or crashes after a game update:** the mod was built for build 27263398. Uninstall it and wait for an update.
- **Other mods:** this conflicts with other mods that replace the goddess. Use only one.

### Content note

Contains drinking, drunkenness, vomiting and blood, as in the original game.

### AI disclosure

The images in this mod were generated and redrawn with an AI image model and reviewed by hand, one by one.

### Copyright

- Amiya and Arknights belong to Hypergryph.
- PUKEY GODDESS SHOT TRICK and its assets belong to their developer and publisher.
- This is a free, unofficial fan work, not affiliated with any of the above. Commercial use and resale are not allowed.
- It will be taken down at any rights holder's request.
