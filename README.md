# Awesome Muse Video 2 Prompts

> 非官方精选合集：收录 Meta **Muse Video 2** 的提示词、可复现案例与开源索引。
> 提示词与示例图均整理自公开上游仓库，版权归原作者 / 相应仓库所有，仅作学习索引。

<!-- SYNC:START -->
## 自动同步案例库（Meta Muse Video 2）

> 由 GitHub Actions 每日从多个公开仓库合并、去重、署名后自动生成。完整索引见 [SYNCED_CASES.md](SYNCED_CASES.md)，结构化数据见 `data/cases.json`。

**当前合计 1386 条案例**（2026-12-20 更新）

同步逻辑见 `scripts/sync.py`，上游清单见 `sources.yml`，可在 Actions 页面手动触发。
<!-- SYNC:END -->

## 关于 Muse Video 2

Meta 于 2026 年 12 月 16 日发布 Muse Video 2（`muse-video-2.0`），单次可生成 **4–30 秒、720p、原生 48 kHz 立体声**视频，支持文生视频（T2V）、图生视频（I2V）、最多 20 张参考图（R2V）、视频重绘（V2V）与尾帧续写（Continue Video），并具备原生对白 / 音效能力。

> 口径说明：本仓库为**非官方**社区索引，模型规格与定价以 Meta 官方与上游仓库为准；标注「第三方」的渠道不等于官方，请自行核对。

## 提示词写法要点

1. **写清时长与画幅**：如 `30s, 9:16, 720p`，先定规格再写内容。
2. **时间码分段**：多镜头用 `0–5s / 5–10s`，每段一个镜头 + 一个主动作 + 一行声音。
3. **对白与音效显式写出**：用引号标对白，注明说话人；`native stereo audio` 可强调原生音画。
4. **参考图一号一职**：`@Image1` 负责身份、`@Image2` 负责环境，避免一张图承担多个语义。
5. **单一主要运镜**：写清机位与移动方式；非常规机位补一句「主体全程在画面内」。
6. **加限制词**：`No subtitles.` / `No background music.` 减少不必要的元素。
7. **编辑 / 续写关键词**：编辑用「编辑视频 / 增加 / 替换」，续写用「向前 / 向后延长 / 延续」。

## 精选案例

首次同步后会自动生成完整案例目录，见 [SYNCED_CASES.md](SYNCED_CASES.md) 与 `data/cases.json`。

## 在线试用

本仓库的 Muse Video 2 提示词可在 [Nor Canvas 提示词库](https://norcanvas.com/prompts) 按模型浏览，或[直接打开视频工作台](https://norcanvas.com/video?utm_source=github&utm_medium=awesome-muse-video-2-prompts)。

## 数据来源

本仓库通过 [sources.yml](sources.yml) 配置上游，由 [sync.py](scripts/sync.py) 自动合并去重。上游包括 BeatAPI、apimodels、freebeatfit、plykitai、mofa-si、joguray821、cheercheung 等公开仓库。各条案例保留作者、原帖链接与来源署名，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 友链

- [LINUX DO](https://linux.do/) —— 感谢社区佬友对开源分享的支持与讨论氛围。
- [Nor Canvas 提示词库](https://norcanvas.com/prompts) —— 在线浏览与试用。

## 免责声明

- 本仓库为**非官方**学习索引，与 Meta 无隶属关系。
- 提示词、示例图与视频版权归原作者 / 上游仓库；镜像仅供教育索引，请勿商用盗用。
- 第三方渠道、价格与可用性随时变化，请自行核实，勿轻信「官方」字样。
