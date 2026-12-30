<img src="assets/icon.svg" width="72" height="72" align="right" alt="Tennis Top Plays">

# Tennis Top Plays · 网球五佳球与十佳球

用 Codex 从整场网球录像里挑出五佳球，或把多场高光剪成年度十佳球。支持个人、双打组合和全场榜单，也可以导入单独挑好的回合和已有的逐拍工程。

**[下载 Codex 安装包 v1.0.0](https://github.com/shikaixuan1994/tennis-top-plays/releases/download/v1.0.0/tennis-top-plays-codex-v1.0.0.zip)** · [版本说明](https://github.com/shikaixuan1994/tennis-top-plays/releases/tag/v1.0.0) · [技能说明](SKILL.md)

## 先试这两句

**从整场录像开始**

> 用 `$tennis-top-plays` 从这两段比赛里剪我的五佳球。我穿白衣黑裤。只选我方得分、我起关键作用的回合。保留场地原声，做竖版。

**接着已有高光剪**

> 用 `$tennis-top-plays` 把这几场高光合成年度十佳球。同一分只留一次，抢七开局那段快速对攻要保留。先给我看编号预览和入选理由。

可以直接说「接着刚才的高光剪我的五佳球」。做双打组合榜时，说明搭档和辨认两人的方法。做全场榜时，双方的好球都能入选。日期、球场、比分、必留球和想排除的回合按需补充。

## 安装到 Codex

1. 下载上面的 ZIP 并解压。打开 `tennis-top-plays` 文件夹，确认里面能直接看到 `SKILL.md`、`agents`、`assets`、`references` 和 `scripts`。
2. 在电脑上的 Codex 打开这个文件夹，发送下面的安装请求。
3. 自检通过后，新开对话，附上录像或可访问的本机路径，再发送上面的剪辑请求。

```text
请检查这个目录中的 tennis-top-plays 技能，把它装到我的 Codex 个人技能目录。
如果已有同名版本请先备份。在独立环境补齐缺少的依赖，运行 scripts/check.py 自检。
```

也可以用浏览器打开解压后的 `assets/开剪单.html`。选好数量、主角、画幅和必留球，把生成的请求复制给 Codex，再附上视频。开剪单可以离线使用。

## 怎么选球

- **先看完整一分。** 结合原速画面核对发球、相持、死球和双方反应。跨文件的同一分尽量接全，重复回放只选一次。
- **再看谁打出了关键一拍。** 个人榜默认本人有关键贡献且本方得分。组合榜默认指定搭档共同上场并得分。想保留精彩丢分可以直接说明。合格回合不足时先给出可用候选。
- **用画面解释排名。** 从第 5 或第 10 名倒数，配封面、动态名次转场、完整原速回合和战术海报。默认保留全场视野，可指定横版、竖版、纯剪辑或只留原声。
- **按素材条件做复盘。** 逐拍核对击球、落点和跑位。三维球路、速度和过网净高是基于画面与球场标定的估算，无法判断时留空。示意轨迹不能用来判定压线或出界。

如果只想剪一场日常高光，可以使用 [Tennis Highlights](https://github.com/shikaixuan1994/tennis-highlights)。本技能可独立安装，已有高光也能直接导入。

## 环境与自检

使用 Python 3.9 或以上、NumPy、OpenCV、Pillow、简体中文字体，以及能编码 H.264 和 AAC 的 FFmpeg。可用本机 FFmpeg 或 `imageio-ffmpeg`。在独立 Python 环境中，从技能目录运行下列命令，依赖齐全时跳过第一行。

```sh
python -m pip install "numpy>=1.23" "opencv-python-headless>=4.7" "Pillow>=9.3" "imageio-ffmpeg>=0.5"
python scripts/check.py
```

自检用临时生成的短片验证中文、音视频编解码、章节和球场投影，无需提交私人比赛素材。更多细节见 [从素材到交付](references/workflow.md) 和 [清单与复核](references/plan.md)。

## 分享与校验

转发给球友时，直接发 [v1.0.0 安装包链接](https://github.com/shikaixuan1994/tennis-top-plays/releases/download/v1.0.0/tennis-top-plays-codex-v1.0.0.zip) 即可。安装包里只有技能和配套文件，无需附上比赛录像或剪辑工程。

- 文件名 `tennis-top-plays-codex-v1.0.0.zip`
- SHA-256 `8bbdf77ddc41c5cd5c175832aa1bdceb607fa42e6378f914dfd715a6c467d692`
