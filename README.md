# 边狱巴士离线图鉴 · AstrBot

在 AstrBot 中用聊天指令查阅《边狱巴士》的人格、E.G.O、敌人、饰品和状态效果。插件自带离线数据，支持名称搜索、ID 详情和显式分页。查询以文字回复，无需配置模型或 API Key。

## 安装

AstrBot 的运行环境需要 **Node.js 20 或更高版本**，且 `node` 可在 PATH 中找到。Docker 部署时，需要在 **AstrBot 容器内**满足这个条件。

1. 在 AstrBot 管理面板打开「插件 → 安装插件 → 从链接安装」。
2. 填入 `https://github.com/Maj-05/astrbot_plugin_limbus`。
3. 安装后发送 `/limbus 帮助`。也可以从本仓库的 Releases 下载 `astrbot_plugin_limbus.zip`，用「从文件安装」上传。

[官方安装步骤](https://docs.astrbot.app/use/plugin.html)

## 命令

| 指令 | 功能 |
| --- | --- |
| `/limbus 帮助` | 查看帮助 |
| `/limbus 人格 李箱 第2页` | 按罪人查人格并翻页 |
| `/limbus 人格 10101` | 按 ID 查看技能和被动详情 |
| `/limbus ego 狐雨` | 搜索 E.G.O |
| `/limbus 敌人 异常体` | 按类型列出敌人 |
| `/limbus 饰品 关键词` | 搜索镜牢饰品 |
| `/limbus 状态 烧伤` | 查看状态说明 |
| `/limbus 图鉴状态` | 查看内置数据统计 |

若配置了其他唤醒前缀，请按 AstrBot 设置替换 `/`。

## 来源

本版本从 [共享图鉴核心](https://github.com/Maj-05/yunzai-limbus-plugin/tree/808417cdeef68bc9304493bcf426c6d399b03756) 提取。此版支持文本图鉴，图片卡片、画廊、抽卡和配队见 [Yunzai 版](https://github.com/Maj-05/yunzai-limbus-plugin)。
