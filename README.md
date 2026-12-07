# 视界 TV 源清单

电视端「视界 TV」的自动配置源清单，通过 GitHub Pages 对外提供。

清单地址：

```
https://soviet123121144.github.io/shijietv/sources.json
```

## 怎么更新

1. 直接编辑本仓库的 `sources.json`；
2. 提交后 Pages 自动重新发布（约 1 分钟）；
3. 电视端每 6 小时检查一次，也可以在「设置 → 自动源清单 → 立即检查」手动触发。

把 `version` 加一便于确认清单确实换过。

## 字段说明

| 字段 | 说明 |
| --- | --- |
| `version` | 清单版本号，仅用于确认发布是否生效 |
| `updatedAt` | 更新时间（ISO 时间或毫秒时间戳） |
| `sources[].name` | 电视上显示的源名称 |
| `sources[].url` | TVBox 配置接口地址，支持相对路径 |
| `sources[].minApi` | 低于此系统版本会被过滤。电视是 Android 4.1 / API 16，填 16 最宽松；要求 Android 5+ 的 Spider 在电视上跑不起来 |
| `sources[].weight` | 排序权重，越大越靠前 |
| `sources[].note` | 备注，仅用于说明 |

## 说明

清单只管「源从哪来」，不存任何影视内容。请只放你有权使用的配置接口，使用风险由部署方自行承担。