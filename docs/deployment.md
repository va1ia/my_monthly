# Vercel 发布与 Supabase 接入

## 目录
- 当前部署
- 日常更新
- Supabase 与预览数据
- 允许来源
- 正式域名
- 验证记录

## 当前部署
- 代码：`https://github.com/va1ia/my_monthly`。
- Vercel：`https://vercel.com/my-monthly/my_monthly`，连接仓库的 `main` 分支，当前生产部署状态 Ready。
- 固定 Vercel 地址：`https://mymonthly-woad.vercel.app/`。
- Application Preset：Other，Root Directory：`./`，无安装或构建命令。原生 HTML、CSS、JavaScript 和 JSON 直接发布；保留 `.html` 与活动目录 URL。
- Supabase：沿用 MM website 项目 `gfeutgwgqjsgegravjxk`，表单函数、数据库和 Contact 邮件工作流独立维护。

## 日常更新
1. 从最新 `main` 创建 `codex/<change>` 分支，修改页面并按改动范围检查；本地预览继续使用 `python3 scripts/tools/preview.py`。
2. 修改首页 Logo 或 Shop 商品素材时，同步运行对应清单生成工具并提交清单，避免首个部署等待 GitHub 工作流补交清单。工具见 [说明](../scripts/tools/README.md)。
3. 提交并推送该分支，查看 Vercel Preview。页面改动检查窄屏、中屏、宽屏、键盘和相关交互。
4. 效果经用户确认后合并到 `main`，Vercel 自动发布生产版本；核对部署 Ready 与线上效果。
5. 若发布异常，可在 Vercel 的部署记录中选择之前成功的版本回滚；之后同步修正代码，避免下次发布恢复问题。

修改 Supabase 函数或数据库时，需要独立部署相应函数或执行经过核对的增量迁移。网页代码推送到 Vercel 不会自动部署 `supabase/`。已有表不要重复建表，数据库变更与前端回滚分别处理。

## Supabase 与预览数据
当前浏览器从 `content/shared/newsletter.json`、`content/contact/form.json` 和活动 `form.json` 读取连接配置；这些配置仍指向已有正式 Supabase 项目。Vercel 环境变量不会自动替换静态 JSON。

当前未安装 Marketplace integration，也未创建测试数据库。后续若需要隔离测试数据，再连接现有项目并明确 Preview / Production 的配置读取及构建方式。仅安装 integration 不会重写前端连接逻辑。

Preview 仅用于页面与交互检查，当前不会自动获得独立数据库。有效表单提交会写入正式数据，Contact 还可能触发邮件。完整提交测试前应先配置隔离测试环境或明确测试数据与邮件影响。

## 允许来源
2026-11-30 已在 Supabase Edge Functions Secrets 保存以下三个配置。它们是公开网站来源列表，不是认证私钥。

| 配置 | 额外保留的本地端口 |
| --- | --- |
| `NEWSLETTER_ALLOWED_ORIGINS` | 4173 |
| `CONTACT_ALLOWED_ORIGINS` | 4173 |
| `EVENT_ALLOWED_ORIGINS` | 4173、4175 |

三项均允许以下站点，另保留对应端口的 `localhost` 与 `127.0.0.1`：
- `https://mymonthly.io`
- `https://www.mymonthly.io`
- `https://mymonthly-woad.vercel.app`
- `https://va1ia.github.io`

来源只包含协议、主机与可选端口，不含路径或末尾斜杠。以上固定 Vercel 地址已允许，不代表所有随机 Preview 地址都允许。需要在线测试某个 Preview 时，先明确数据去向，再加入该项目的准确来源；不得泛放行所有 `*.vercel.app`。配置修改时保留原有来源列表，实际环境配置优先于函数源码默认值。

## 正式域名
目标正式域名为 `mymonthly.io`。2026-11-30：Vercel 中已添加根域名及 www，但 Domains 设置显示两者为 Invalid Configuration，Chrome 访问根域名出现 HTTPS 协议错误。默认 Vercel 地址正常。此记录不代表正式域名已可用。

Vercel 当次展示需要在 GoDaddy 核对并更新的记录如下；后续操作前再次以 Vercel Domains 页的实际值为准：

| 类型 | 名称 | 值 |
| --- | --- | --- |
| A | `@` | `216.198.79.1` |
| CNAME | `www` | `28cbc8e81a74a7e2.vercel-dns-017.com.` |

仅调整网站对应记录，保留邮箱 MX、验证 TXT 等无关记录。当前 Vercel 路由为根域名 308 跳转到 www，www 绑定 Production。DNS 生效后需要刷新 Vercel 域名状态，并验证两个域名的 HTTPS、跳转和表单。此任务尚未修改 GoDaddy DNS。

## 验证记录
2026-11-30：
- Vercel 固定地址的首页、Contact、活动详情返回 HTTP 200；Chrome 查看了首页和活动页的桌面效果及导航加载。
- 三个表单接口分别从固定 Vercel 地址、根域名、www 来源发送 OPTIONS，均返回 204 且 `Access-Control-Allow-Origin` 正确。
- 三个接口对未授权示例来源返回 403。
- 使用前端公开 key 从固定 Vercel 来源发送空 JSON，三个接口均返回 400 且保留正确 CORS 头。
- 本次没有提交有效表单、写入测试报名或触发 Contact 邮件；上述检查不等同于完整提交及数据库落库验证。
- 本次未改页面布局，未重新执行响应式全站验收；正式域名 HTTPS 仍待 DNS 配置完成后复核。
