# 分流规则（自动发布）

本仓库由私有源码仓库的 GitHub Actions 每天自动生成并推送，**请勿直接修改**。

适用于 Shadowrocket 和 OpenClash（Mihomo）。不含任何节点、订阅或凭据。

## 文件

| 路径 | 说明 |
|---|---|
| `shadowrocket.conf` | Shadowrocket 完整配置（引用下方规则集） |
| `shadowrocket/*.list` | Shadowrocket RULE-SET |
| `clash/*.txt` | Mihomo rule-provider（`domain` / `ipcidr` / `classical`，`format: text`） |
| `openclash.yaml` | OpenClash rule-providers 与 rules 片段 |
| `build-info.json` | 构建时间、每个规则集的条数与来源 |

## 许可

规则数据部分来自 GPL-3.0 许可的上游，因此本仓库整体以 GPL-3.0 发布，见 [LICENSE](LICENSE) 与 [NOTICE.md](NOTICE.md)。
