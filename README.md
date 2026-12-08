# family-tv-config

Family TV（家庭电视直播）**播放列表发布通道**，通过 GitHub Pages 对外提供 `channels.m3u`。

## 状态

- **播放列表内容尚未发布**：当前所有候选直播源均为 `candidate`（未做合法性审核），按项目红线，未经审核的源不进入公开发布通道；待仓库所有者完成合法性判定后再推入 `channels.m3u`。
- 因此本仓目前只有本 README，Pages 启用后链路即打通，后续推入文件即生效。

## 计划发布的内容

| 文件 | 说明 |
|---|---|
| `channels.m3u` | 每日重新采集 + 实测生成的播放列表（`#EXTM3U`），按目标台 / 其他可播 / 中继兜底 / 新挖 分组 |

访问地址：`https://antclaw-pek.github.io/family-tv-config/channels.m3u`

## 边界

- 本仓**只放发布产物**，不含 PRD、设计文档、内部报告与任何密钥。
- 源的合法性由仓库所有者判定；本仓内容全部为技术验证用途的候选源。
