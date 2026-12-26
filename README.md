# 边狱巴士离线图鉴 · AstrBot

在 AstrBot 中用聊天指令查阅《边狱巴士》的人格、E.G.O、敌人、饰品和状态效果。插件自带离线数据，支持名称搜索、ID 详情和显式分页。默认以文字回复，无需配置模型或 API Key。

## 安装

AstrBot 的运行环境需要 **Node.js 20 或更高版本**，且 `node` 可在 PATH 中找到。Docker 部署时，需要在 **AstrBot 容器内**满足这个条件。

1. 在 AstrBot 管理面板打开「插件 → 安装插件 → 从链接安装」。
2. 填入 `https://github.com/Maj-05/astrbot_plugin_limbus`。
3. 安装后发送 `/limbus 帮助`。也可以从本仓库的 Releases 下载 `astrbot_plugin_limbus.zip`，用「从文件安装」上传。

[官方安装步骤](https://docs.astrbot.app/use/plugin.html)

## 命令

| 指令 | 功能 |
| --- | --- |
| `/limbus 下一页`、`/limbus 上一页`、`/limbus 1` | 5 分钟内翻图鉴列表或选当前页条目 |
| `/limbus 图片 人格 10101` | 调用宿主渲染图文卡，失败回退文本 |
| `/limbus 人格排行 速度`、`/limbus 人格筛选 破裂 000` | 排行、条件筛选，追加“第2页”翻页 |
| `/limbus 技能计算 11005`、`/limbus 人格对比 10101 10102` | 威力估算与对比 |
| `/limbus 罪孽资源 10101 ego 20101` | 罪孽收支 |
| `/limbus 镜牢推荐 烧伤`、`/limbus 配队 破裂` | 关键词推荐 |
| `/limbus 抽卡 10` | 娱乐模拟，不代表真实卡池 |
| `/limbus 弱点 8001`、`/limbus 弱点 打击 第2页` | 查询敌人弱点、按攻击类型反查 |
| `/limbus 人格收藏 10101`、`/limbus 取消收藏 10101` | 增删个人收藏 |
| `/limbus 人格收藏` | 查看收藏，可翻页和选序号 |
| `/limbus 帮助` | 查看帮助 |
| `/limbus 人格 李箱 第2页` | 按罪人查人格并翻页 |
| `/limbus 人格 10101` | 按 ID 查看技能和被动详情 |
| `/limbus ego 狐雨` | 搜索 E.G.O |
| `/limbus 敌人 异常体` | 按类型列出敌人 |
| `/limbus 饰品 关键词` | 搜索镜牢饰品 |
| `/limbus 状态 烧伤` | 查看状态说明 |
| `/limbus 图鉴状态` | 查看内置数据统计 |

若配置了其他唤醒前缀，请按 AstrBot 设置替换 `/`。

## v2.3.0 运行说明

`/limbus 饰品筛选 烧伤 3级` 按技能效果和级别查饰品；`/limbus EGO筛选 浮士德 HE 烧伤` 支持追加 `觉醒:充能`、`侵蚀:束缚`、`费用:嫉妒2` 等条件。筛选结果用“第2页”显式翻页，详情用类型加 ID 查询。

收藏按来源、会话和用户隔离，最多 500 条。SQLite 存档 `favorites.sqlite3` 位于宿主插件数据目录，旧宿主回退到 `~/.astrbot/astrbot_plugin_limbus/`。迁移时请先停止插件再备份。

首次查询启动本地 Node 子进程，后续复用；卸载时关闭。图片指令会使用 AstrBot 配置的渲染服务（可能在外网），默认文本查询不需要网络。图片是文字排版卡，不含云崽立绘。
数据为离线快照，更新后请重载插件。共享核心与 [云崽版](https://github.com/Maj-05/yunzai-limbus-plugin) 同步。
