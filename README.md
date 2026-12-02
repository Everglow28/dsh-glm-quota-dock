# dsh-glm-quota-dock

[![GitHub Release](https://img.shields.io/github/v/release/Everglow28/dsh-glm-quota-dock?display_name=tag&sort=semver&color=1f6feb)](https://github.com/Everglow28/dsh-glm-quota-dock/releases/latest)
[![npm](https://img.shields.io/npm/v/dsh-glm-quota-dock?color=cb3837&logo=npm)](https://www.npmjs.com/package/dsh-glm-quota-dock)
[![Last Commit](https://img.shields.io/github/last-commit/Everglow28/dsh-glm-quota-dock/main?color=8250df)](https://github.com/Everglow28/dsh-glm-quota-dock/commits/main)
[![License: MIT](https://img.shields.io/badge/license-MIT-2da44e)](LICENSE)
![Platform](https://img.shields.io/badge/platform-DeepSeek%20Harness-1f6feb)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-2ea44f)](https://github.com/Everglow28/dsh-glm-quota-dock/pulls)

[DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) 插件:在会话输入框下方的统计行内,常驻一个 **GLM Coding Plan 额度 pill**,实时显示各窗口用量百分比。

A lightweight DeepSeek Harness plugin that shows your GLM Coding Plan quota as an always-visible pill in the composer stats row.

```
◔ GLM 5h 9% · 周 45% · 工具 7% · 🕐 2h 15m
```

## 截图

> v1.5.0 双列卡片式详情面板(布局自 v1.3.2 起未变;截图摄于 v1.3.1,24h 用量卡为展开态;v1.3.2 起该卡默认折叠,点击头部展开。Lite 档模拟数据、本地渲染,着色与布局与真实环境一致):

| 正常(<80%,绿/蓝) | 告警(≥80%,琥珀) | 临界(≥95%,红) |
| :---: | :---: | :---: |
| ![详情面板 正常(45%)](docs/images/panel-45.png) | ![详情面板 告警(88%)](docs/images/panel-88.png) | ![详情面板 临界(99%)](docs/images/panel-99.png) |

## 特性

- **实时额度**:输入框统计行内常驻 pill,60 秒轮询(Host 下发,`minIntervalSec` 可调,下限 30 秒;首帧前本地 30 秒兜底);pill 百分比与详情卡片共用同一套强调色(5h 蓝 `#0B7FFF`、工具紫 `#9E77ED`、周窗口青、积分琥珀),≥80% 琥珀、≥95% 红同步覆盖
- **5h 重置倒计时**:pill 末尾常驻 5 小时窗口的重置倒计时(悬浮看具体时刻),颜色跟随 5h 窗口;面板内 5h 卡片头部右侧展示倒计时
- **仅在 GLM 会话显示**:通过会话的模型选择投影判断,只有当前会话的 provider id 属于已知 Coding Plan 路由(`zai`、含 `coding` 的 id,或 `zhipu`/`bigmodel` 等)且使用 `glm-*` 模型时才渲染;非 GLM 会话完全零请求。注意模型选择投影不含 baseURL,同一 id 指向纯 API 计费端点时无法自动区分
- **点击详情**:双列卡片式面板 —— 每个窗口一张卡片(标题 + 大号百分比 + 右侧重置时刻 + 5px 粗进度条,正常态按卡片着色),绝对用量(如工具调用 7/100)与各模型明细折叠进卡片悬浮提示;24 小时用量卡**默认折叠**(只显示标题与 24h 总 token,点击头部展开小时级 token sparkline、按模型明细与调用次数;展开状态会话内记忆,刷新/新会话回到默认折叠),另有档位徽标(悬浮看套餐版本说明)、一键打开官方用量页、手动强制刷新
- **空闲降频**:页面可见但 5 分钟无操作时自动降为 5 分钟一轮,恢复操作立即刷新;最小化/切走完全停止
- **插件版本与一键更新**:面板页脚显示插件版本号(灰色小字,与套餐档位无关);每小时静默检查一次新版本(由 Host 经 pnpm 同源的 registry 查询,镜像/代理与安装一致;失败不打扰),有更新时出现「可更新」绿色药丸,点击弹出确认气泡,确认后由 Host 端执行 pnpm 自更新并自动刷新页面;若 Host 半部也随升级变更,页脚会提示「宿主待重启」(重启 DSH 后生效),反之页面落后于 Host 时提示「页面待刷新」;插件配置 `enableSelfUpdate: false` 可关闭自更新入口
- **套餐版本自适应**:V1(5h + 月度)、V2(含周窗口)、新版积分制均按响应字段自动识别展示;**个人版 `unit 6` 按周窗口显示,团队版 CREDIT 的 `unit 6` 保持通用标签**(月/滚动周语义随档位变化,不硬编码);**积分窗口也会出现在 pill 里**(积分制用户不再只看到「GLM ·」),未知形状回退到「额度」段而不是空段
- **密钥不出本机**:API Key 只在 Host 进程内解析与使用,浏览器仅拿到聚合后的百分比;路由挂在 DSH `/api` 信任栅栏与浏览器鉴权之后

## 要求

- DeepSeek Harness **0.2.1-rc.5 或更新**(`<0.3.0`;Desktop 或 `dsh web`)
- 已在 DSH 模型页配置 GLM Coding Plan 供应商(内置 `zai`,或自定义 `zai-coding-cn` 等),其 API Key 会通过凭据引用自动解析(默认依次尝试 `ZAI_CODING_CN_API_KEY`、`ZAI_API_KEY`)

> 插件在 `package.json` 中声明了宿主要求(`engines.dsh` 与 `peerDependencies["@deepseek-ai/dsh"]`),不兼容的宿主会在安装/激活时被 DSH 插件管理器拦截。

> [!NOTE]
> 作者仅在 **Lite 档(历史版本 V1:5 小时窗口 + 月度工具额度)** 上实际验证过。V2(含周窗口)与新版积分制是按官方响应字段做的适配,逻辑上兼容但未经真机验证;如显示异常,欢迎提 issue 附上返回结构。

## 安装

插件零构建、零依赖,已发布到 npm,最简单的安装只需一条命令。

**方式 A:npm(推荐)**

```bash
dsh plugin --profile <你的profile> add dsh-glm-quota-dock
```

**方式 B:让 DSH 会话里的 Agent 安装**(任何 profile 通用)

把仓库地址交给 DSH 会话里的 Agent:

> 请用 plugin_manager 的 install_bundle 安装 https://github.com/Everglow28/dsh-glm-quota-dock

Agent 会克隆仓库并把 bundle 装进当前 profile,安装成功后按提示**重启 DSH + 刷新网页**即可。

**方式 C:`dsh` CLI + git clone**

```bash
git clone https://github.com/Everglow28/dsh-glm-quota-dock.git
dsh plugin --profile <你的profile> add <克隆目录的绝对路径>
```

**方式 D:手动**

把仓库克隆/复制到 `~/.dsh/profiles/<profile>/node_modules/dsh-glm-quota-dock/`,并在该 profile 的 `cordis.patch.yml` 追加:

```yaml
- insert:
    - id: glm-quota-dock
      name: 'dsh-glm-quota-dock'
      config:
        endpoint: https://open.bigmodel.cn
        minIntervalSec: 60
```

安装后**重启 DSH**(Host 半部需要随进程加载),再**刷新网页**(Client 半部)。

## 配置

在安装时生成的 Cordis entry 的 `config` 下调整(改完重启):

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `endpoint` | `https://open.bigmodel.cn` | 全球站用户改为 `https://api.z.ai` |
| `minIntervalSec` | `60` | 上游最小请求间隔(秒),下限 30 |
| `apiKeyRef` | `ZAI_CODING_CN_API_KEY` → `ZAI_API_KEY` | 凭据引用名(与模型页写入的引用一致;留空时按顺序尝试两个默认引用) |
| `apiKey` | 无 | 直接内联 key(不推荐,优先用凭据引用) |
| `organizationId` | 无 | 团队版 Coding Plan 的组织 ID(`org-` 开头);与 `projectId` 同时配置即启用团队模式 |
| `projectId` | 无 | 团队版 Coding Plan 的项目 ID(`proj_` 开头) |
| `registry` | 读 npm 配置,缺省 `https://registry.npmjs.org` | 「可更新」检查用的 registry,应指向与 pnpm 安装一致的源 |

### 团队版 Coding Plan

公司团队版(组织维度)的 key 与个人版行为不同:监控接口默认按**个人套餐**解析,
团队版 key 直接查询会返回 `{"code":500,"msg":"当前用户不存在coding plan"}`。
此时需同时配置 `organizationId` + `projectId` 启用团队模式,插件会改用
`?type=2` 并附带 `Bigmodel-Organization` / `Bigmodel-Project` 请求头查询团队额度。

#### 第一步:获取两个 ID

1. 用浏览器登录 [bigmodel.cn](https://bigmodel.cn) 控制台,进入
   **团队版 Coding Plan → 用量统计** 页面。
2. 按 **F12**(macOS:`⌥⌘I`)打开开发者工具,切到 **Network(网络)** 面板。
3. 刷新页面,在过滤框输入 `quota`,找到 `quota/limit` 请求。
4. 点开该请求 → **Request Headers(请求标头)**,复制两行的值:
   - `bigmodel-organization: org-xxxxxxxx...` → `organizationId`
   - `bigmodel-project: proj_xxxxxxxxx...` → `projectId`

组织/项目切换器里能看到组织与项目的**名称**,但 **ID 目前只在请求头中出现**,
必须从 DevTools 抄一次。这两个 ID 是固定值,填一次即可,不是敏感凭据;
但**不要把 API key 或控制台登录 token 提交到任何公开仓库**。

#### 第二步:写入配置

编辑 **profile 目录下的 `cordis.patch.yml`**(默认 `~/.dsh/profiles/desktop/cordis.patch.yml`,
这是你的补丁层,插件的 entry id 为 `glm-quota-dock`),追加一段:

```yaml
- id: glm-quota-dock
  config:
    organizationId: org-xxxxxxxxxxxxxxxx
    projectId: proj_xxxxxxxxxxxxxxxx
```

如果文件里已有 `- id: glm-quota-dock` 段(比如之前改过 endpoint 等),把两个
字段加进已有的 `config` 下即可,不要重复整段。

#### 第三步:重启并验证

1. **重启 DSH**(Host 半部随进程加载,改配置必须重启)。
2. **刷新网页**(Client 半部)。团队模式下 pill 名称会显示「GLM 团队 / GLM Team」,
   详情面板出现团队额度卡片(百分比 + 重置时间)。
3. 如果 pill 报 `GLM !`,悬停可看错误原因;确认两个 ID 复制时没有带多余空格。

#### 已知差异

- 团队版模型用量接口(`model-usage`)对组织维度返回空数据(团队页面用的是另一组
  统计接口),因此团队模式下 24h 用量卡片可能为空;额度 pill 与额度卡片不受影响。
- 团队限额的窗口语义(`unit` 字段)随套餐档位变化(观察到「5 小时 + 月度」与
  「5 小时 + 滚动周」两种组合),插件对无法识别的窗口只显示「积分」基础词,
  不猜测窗口名;百分比与重置时间始终准确。

## 工作原理

```
凭据服务解析 API Key(与 zai-coding-cn 模型路由同一把 key)
        │
        ▼
Host 半部调用官方监控端点(裸 key 鉴权,与官方 glm-plan-usage 一致):
  GET {endpoint}/api/monitor/usage/quota/limit     ← 各窗口百分比/重置时间
  GET {endpoint}/api/monitor/usage/model-usage     ← 近 24h 按模型用量
        │  60s 内存缓存 + 并发去重,手动刷新另加 5s 节流
        ▼
注册认证路由(DSH /api 信任栅栏 + 浏览器签名 cookie):
  GET  /api/glm-quota          聚合额度
  GET  /api/glm-quota/version  最新版本(经 pnpm,registry/代理与安装同源)
  POST /api/glm-quota/update   一键自更新
        │
        ▼
Client 半部:同源 fetch,60s 轮询(空闲降频,Host 下发周期),渲染 pill 与详情面板
```

数据来自智谱官方监控接口(与官方 `glm-plan-usage` 插件同源),轮询频率保守,不触碰任何非公开接口。

## 卸载

```bash
dsh plugin --profile <你的profile> remove "dsh-glm-quota-dock"
```

或让 Agent 调 `plugin_manager remove_bundle`。移除后重启 + 刷新页面。

## 常见问题

- **pill 不显示?** 确认当前会话使用的是 Coding Plan 路由下的 glm 模型;确认凭据引用已配置(面板报错时悬停 "GLM !" 可看原因);Host 半部改动需要重启而非刷新

## License

[MIT](LICENSE)
