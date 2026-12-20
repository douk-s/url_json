# GiYU 严格实测配置订阅（2026-12-21）

已订阅下方链接的用户在源分组管理中更新对应分组即可，无需重新添加。

12 月 21 日新增 4 个来源。非凡资源、暴风资源和古诗集可搜索「西游记」，Bug Martini 上下篇可搜索「New York Trip」或「Kickstarter」。

| 文件 | 类型 | 条目 | raw 地址 |
|---|---|---:|---|
| `strict-novel.json5` | 小说 | 103 | https://raw.githubusercontent.com/douk-s/url_json/refs/heads/main/strict-novel.json5 |
| `strict-comic.json5` | 漫画 | 64 | https://raw.githubusercontent.com/douk-s/url_json/refs/heads/main/strict-comic.json5 |
| `strict-video-general.json5` | 视频：影视及动画 | 14 | https://raw.githubusercontent.com/douk-s/url_json/refs/heads/main/strict-video-general.json5 |
| `strict-video-public-series.json5` | 视频：其他公开系列 | 124 | https://raw.githubusercontent.com/douk-s/url_json/refs/heads/main/strict-video-public-series.json5 |
| `strict-video.json5` | 视频：全部 | 138 | https://raw.githubusercontent.com/douk-s/url_json/refs/heads/main/strict-video.json5 |

在手机 GiYU 的“源分组管理”点击右下角“+ → 添加订阅”，填写订阅名称、粘贴对应 raw 地址并选择正确类型（小说 / 漫画 / 视频），分组类型必须与文件类型匹配。

- 推荐视频优先订阅 `strict-video-general.json5`（影视及动画 14 条）；`strict-video-public-series.json5` 是教育、会议、创作或社区等公开系列 124 条，不属于影视剧站。
- `strict-video.json5` 是上面两个视频文件的合集。**合集与分包二选一订阅，不要同时订阅。**
- 原有 `abc.json5` 保持不变。

兼容提示：泰拉记事社（terra-historicus.hypergryph.com）需要第25轮起支持 `numberedImageMetadata` 与 `rowNumber` 的阅读引擎；旧版 APK 请跳过该条或先升级应用。

验证口径：小说和漫画逐站至少两部作品、每部至少两章，验证正文或完整章节图片逐张解码与切章返回；视频在隔离 Android 模拟器使用 Media3 验证实际出画、非静音 PCM 音频、连续播放、拖动恢复与切集。演示和只返回播放链接的配置不计入。站点内容可能变化，通过不代表永久可用。

文件哈希与统计见 `strict-manifest.json`。前 301 条的原始严格验收阶段包 `strict-301-import-round35.zip` 保存在本地工作区。
