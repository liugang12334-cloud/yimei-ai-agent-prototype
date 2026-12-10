# 会员制医美 AI 智能体 · 四端演示原型

单文件静态 HTML 原型，无需后端，可直接在线预览。

| 端 | 文件 | 在线地址 |
| --- | --- | --- |
| PC 端后台 | `pc-admin.html` | https://liugang12334-cloud.github.io/yimei-ai-agent-prototype/pc-admin.html |
| C 端客户 | `c-member.html` | https://liugang12334-cloud.github.io/yimei-ai-agent-prototype/c-member.html |
| 合伙人端 V1.1 | `partner-v1.1.html` | https://liugang12334-cloud.github.io/yimei-ai-agent-prototype/partner-v1.1.html |
| SaaS 管理运营端 | `saas-admin.html` | https://liugang12334-cloud.github.io/yimei-ai-agent-prototype/saas-admin.html |

导航首页：https://liugang12334-cloud.github.io/yimei-ai-agent-prototype/

## 演示说明

- PC 端后台演示账号：`admin` / `123456`
- C 端会员登录：任意 11 位手机号 + 验证码 `123456`
- C 端管家登录：账号 `li` / 密码 `123456`
- 数据仅保存在浏览器 localStorage，刷新或清空缓存后恢复初始状态。
- 多租户：默认租户 `t_yimei` 沿用原存储键，历史数据完整保留；其他租户按 `medT_<租户ID>_` 命名空间隔离。PC 顶栏可切换租户并进入 SaaS 运营端。
- 租户功能开关与启停为前端演示口径，正式上线须以服务端鉴权与数据库级隔离为准。

## 源文件

工作区 `output/医美AI智能体_三端/` 下的四个 HTML（`PC端后台.html`、`C端客户.html`、`合伙人端_V1.1.html`、`SaaS运营管理端.html`）为唯一源文件，本仓库为发布副本；发布时中文文件名分别映射为 `pc-admin.html`、`c-member.html`、`partner-v1.1.html`、`saas-admin.html`，并同步替换跨页链接。
