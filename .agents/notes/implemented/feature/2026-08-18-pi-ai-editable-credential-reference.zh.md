# Agent Note：pi-ai 提供方卡片上可编辑的凭据引用名

Status: implemented

[English](2026-08-18-pi-ai-editable-credential-reference.md) | 中文

## 问题

pi-ai 路由的 profile 早已能通过 `apiKeyEnv` 指定其凭据——可以是任意环境变量
或凭据引用名，不限于派生出的 `<ROUTE>_API_KEY`
（`packages/llm/llm-pi-ai/src/config.ts`，`z.string().role('credential-ref')`）。
Anthropic 自己的 wire 实现已经能按形状识别 Claude Code OAuth token
（`sk-ant-oat...`），并自动切换为 `Authorization: Bearer` 外加所需的 beta
header，本仓库无需为此做任何事。但模型设置页的 `ProviderEditor` 从不询问引用
名——它总是派生 `<ROUTE>_API_KEY`，只接受密钥值本身
（`.agents/notes/implemented/architecture/2026-07-30-web-config-plane.md`，
「以手写编辑器取代 schema 模型层渲染器」）——因此想让 `anthropic` 路由指向按
惯例存在 `CLAUDE_CODE_OAUTH_TOKEN` 名下的 Claude Code OAuth token，就必须手改
`settings.yaml`/`cordis.yml`；页面本身没有提供这条路径。

## 决策

`pi-ai` 这一族的卡片，在既有的折叠自定义区里多了一个精选字段——「凭据引用
名」，只对 `pi-ai` 路由可编辑（`deepseek` 不在内：它是单一固定适配器，很少
需要非默认引用）。该字段通过卡片上其余可选字段共用的同一个 `setField`
helper 读写 draft 上的 `apiKeyEnv`：填入名称即覆盖派生默认值，清空则恢复自
动派生。`2026-07-30-web-config-plane.md` 中此前的简化决策——用手写卡片取代
通用的 schema 驱动渲染器，因为通用表单读起来像一堆没有样式的字段——保持不
变；这里只是新增一个具名的精选字段，而不是把那个渲染器请回来。

同一次 Apply 里既填引用名又贴密钥，需要一处修复：`applyOnce` 里写入凭据时
此前用的是根据*已存储* profile 算出的 `keyRef`，于是同一次编辑里新填的引用
名会导致密钥被存到旧名字下面。现在这次写入改为使用
`stringAt(next, 'apiKeyEnv') ?? keyRef`，从 `next`——即将要落盘的 draft，其
中已经带有用户填的覆盖值，或是既有自动派生逻辑算出的结果——读取引用名，密
钥因此落在这次 Apply 实际保存的那个引用名下面。

## 备选方案

- **只写文档，不改 UI。** `apiKeyEnv` 一旦手写进配置就已经接受任意名称，写
  一条 README 用法即可零代码实现。否决原因：走到这条路径仍要离开设置页去手
  改配置文件，而设置页存在的意义正是避免这一步。
- **把这个字段同时扩展到 `deepseek` 那一族。** `llm-deepseek` 同样带有
  `apiKeyEnv` 这个配置字段，改动本可对称。暂缓：DeepSeek 是单一固定适配器，
  重新指定其引用是很少见的需求，且现有卡片没有逐路由的身份可供这个决定挂
  靠——以后有需要时再扩展，不必现在就动这次的发布范围。
- **把 `CLAUDE_CODE_OAUTH_TOKEN` 内置为 `anthropic` 路由的默认回退。** 这样
  完全不用改 UI，但会把某一个提供方的环境变量命名习惯硬编码进适配器——这种
  随部署而变的选择应该落在用户可设置、经过校验的 `Config` 字段里，而不是
  适配器为某一个路由 id 特例出来的 `DEFAULT_*` 常量。
- **对填入的引用名做格式校验。** 卡片上其余的自由文本字段（`baseURL`、
  `displayName`）都是接受任意输入，在真正用到那个值时才失败；一个无效的引
  用名早已能在凭据解析处响亮而准确地失败（`llm-pi-ai: no credential for
  provider route "..."`）。再加一个 UI 侧校验器只是重复这同一个失败面，不
  会带来新信息。

## 影响

已经把 Claude Code OAuth token 导出（或存储）在 `CLAUDE_CODE_OAUTH_TOKEN`
名下的用户——或者任何其他 `pi-ai` 路由用任何其他名字——现在可以完全在模型设
置页里把路由指向它。在此前已保存过的字段上清空该字段，会 unset `apiKeyEnv`
并让路由回到 provider-native/自动派生的认证方式；此前存在旧引用名下的凭据
不会被删除（成为孤儿数据，与这里其余设置编辑留下陈旧数据的方式一致），而
把某条路由的引用名改回派生默认值那个名字时，会悄然开始接管那个名字下已经
存在的任何凭据——这与派生逻辑本身早已具备的潜在行为一致。删除一行时清理
*已配置*凭据的范围仍然只限于精确匹配派生出的 `<ROUTE>_API_KEY` 目标
（`packages/client/ui-settings-models/README.md`，「凭据清理刻意收窄」），
因此使用自定义引用名的行无论如何都不受这条路径影响。

## 测试

`components.client.spec.tsx` 新增了覆盖：在一个尚未配置的 `pi-ai` 路由上，同
时填入自定义引用名与粘贴密钥（断言 `settings.mutate` 的操作与
`credentials.set` 的调用都使用了填入的名称，这正是 `applyOnce` 修复之后才
正确的行为），以及清空此前已保存的引用名会恢复为派生默认值。
`provider-form.client.spec.tsx` 中针对 `openai` 与手写声明的 `acme-gateway`
卡片的字段范围断言，也更新为在期望顺序中包含这个新字段。
