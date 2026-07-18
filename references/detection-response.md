# 网站爬虫检测与授权采集端应对矩阵

## 目录

- [使用方法](#使用方法)
- [检测与应对矩阵](#检测与应对矩阵)
- [常见阻断表现](#常见阻断表现)
- [安全改造模式](#安全改造模式)
- [证据与置信度](#证据与置信度)
- [参考资料](#参考资料)

## 使用方法

将本文件作为诊断地图，不要把任一信号当作确定结论。现代反自动化系统通常组合网络、协议、浏览器、会话和行为信号，并可能由机器学习统一评分。先收集证据，再选择不会隐匿身份的最小改造。

## 检测与应对矩阵

| 检测层 | 网站常用手段 | 可观察信号 | 授权采集端应对 |
|---|---|---|---|
| 策略与身份 | robots.txt、API Key、签名请求、可验证爬虫身份、User-Agent 规则 | robots 禁止路径、401/403、API 文档、身份验证说明 | 遵循规则；使用官方 API/Feed；申请 Key、服务账号或白名单；使用真实且可联系的 User-Agent |
| IP 与网络 | IP/ASN/地域信誉、数据中心分类、单 IP/网段配额、连接数 | 特定出口失败、429、连接被重置、边缘服务商错误页 | 使用约定的固定出口；申请白名单；降低连接数和并发；不要用代理轮换掩盖来源 |
| 速率与容量 | IP、会话、账号、端点等多维限流；突发和滑动窗口 | 429、`Retry-After`、速率头、随并发升高而失败 | 尊重服务端等待时间；全局限速；指数退避加抖动；缓存、批量、去重和增量同步 |
| TLS/HTTP | TLS、HTTP/2/3、连接和请求头组合的一致性或异常评分 | 同一业务在不同客户端栈表现不同；握手或协议错误 | 升级并固定标准客户端库；避免手工拼装矛盾请求头；与站点方共同检查网关日志 |
| 请求语义 | 方法、Content-Type、Accept、来源流程、参数顺序、CSRF | 400/403、重定向、接口返回登录页、表单提交失败 | 按公开文档和正常应用流程构造请求；正确处理重定向、CSRF 和内容协商 |
| JavaScript/浏览器 | JavaScript 执行证明、WebDriver/自动化标记、浏览器对象与 API、权限、插件、语言、屏幕、WebGL、Canvas、跨 frame/worker 一致性 | 挑战脚本、需要首个 HTML 请求、浏览器成功而纯 HTTP 失败、检测页报告能力缺失或上下文不一致 | 页面确需渲染且授权允许时使用未修改的标准浏览器；固定受支持的浏览器版本与启动方式；加载必要资源；不要隐藏 WebDriver 或伪造环境 |
| 会话与设备 | Cookie、令牌、会话连续性、设备/网络关联、一次性 nonce | 首次成功后失败、Cookie 缺失、令牌过期、跨请求状态不一致 | 使用隔离且持久的 Cookie Jar；实现正规登录和刷新；保持同一授权身份的会话连续性 |
| 行为 | 访问间隔、并发、导航顺序、重复率、昼夜模式、资源加载模式 | 运行一段时间后阻断；低速成功；高重复路径失败 | 调度到约定窗口；限制并发；按增量队列抓取；避免无效重复；不要模拟随机人类行为 |
| 业务规则 | 每账号/资源配额、搜索深度、导出限制、敏感字段和交易风控 | 只有特定端点或深分页失败；浏览可用但操作受限 | 使用专用合作接口；申请更高配额；缩小字段与时间范围；将批量任务交给站点方导出 |
| 挑战与诱捕 | CAPTCHA、Managed Challenge、隐藏字段/链接、蜜罐、tarpit | 挑战页、隐藏表单、极慢响应、成功码但异常内容 | 停止自动化并联系站点方；使用测试环境、白名单或机器对机器认证；不要代解或规避 |
| 软封禁与差异化内容 | 空数据、陈旧内容、降级页面、结构变化、条件性响应 | 200 但记录骤减、字段缺失、校验和异常、浏览器内容不同 | 加入数量、时间戳、Schema 和抽样校验；保留对照基线；发现异常即暂停写入下游 |

## 常见阻断表现

### 403 Forbidden

403 可能来自权限、CSRF、WAF、地域策略或反自动化规则。检查响应来源、请求 ID、认证状态和同端点的正常基线。不要把所有 403 都归因于 IP 或浏览器指纹。

### 429 Too Many Requests

优先解析 `Retry-After` 和服务商的速率头。让同一目标的工作线程共享限速状态；等待期间不要由其他线程继续冲击端点。没有等待提示时，使用有上限的指数退避和抖动，并降低长期速率。

### 挑战页或重定向循环

确认页面是否要求交互式用户验证、JavaScript、Cookie 或重新认证。机器对机器任务不应自动解决交互式挑战；申请 API、服务身份或白名单。

### 200 但内容异常

校验 Content-Type、最终 URL、页面标题、Schema、记录数、关键字段、时间戳和业务不变量。把登录页、挑战页、空壳 HTML 和降级数据识别为失败，避免污染下游数据。

### 浏览器成功、HTTP 客户端失败

依次比较认证流程、Cookie/CSRF、重定向、JavaScript 渲染、内容协商和协议栈。若业务本质是公开 API，优先让站点方提供稳定接口；若确为前端应用且授权允许，再使用标准浏览器自动化。

### 浏览器检测页出现失败项

先保存浏览器品牌与版本、自动化框架版本、操作系统、是否 headless、启动参数、容器/远程桌面环境和完整结果截图。按
[Sannysoft 浏览器环境检测清单](sannysoft-browser-checks.md) 分组分析。失败项只能说明某个公开探针观察到了异常，
不能单独证明目标站点使用同一规则，也不能证明实际阻断由该项造成。优先与同版本、同平台的手动启动浏览器做单变量
对照；修复版本错配、依赖缺失、权限策略、GPU 初始化或页面资源加载等正常兼容性问题，不注入指纹覆盖脚本。

## 安全改造模式

### 限速与退避

- 为站点、身份和端点分别设置并发与速率上限。
- 优先遵循服务端等待时间；否则使用有最大值和最大次数的指数退避。
- 采用抖动避免多个工作线程同时重试。
- 为 401/403、挑战页和语义错误设置停止条件，不把它们当作瞬时错误无限重试。

### 减少请求量

- 缓存不频繁变化的资源。
- 使用 ETag、`If-None-Match`、Last-Modified 和 `If-Modified-Since`。
- 按稳定游标、更新时间或业务主键增量同步。
- 在队列入口去重，并为任务设置幂等键和断点。
- 只请求授权任务所需字段与范围。

### 身份与会话

- 使用站点方签发的 API Key、OAuth 客户端或服务账号。
- 将凭据放入密钥存储，不写入日志或技能输出。
- 为每个授权身份维护独立会话，正确刷新令牌。
- 不冒充浏览器、搜索引擎爬虫或其他合作方。

### 内容完整性

- 校验最终 URL、状态、媒体类型、Schema 和关键字段。
- 对记录数、价格、库存、时间戳等业务指标设置合理阈值。
- 对异常批次隔离、报警并暂停写入，不静默接受降级内容。

## 证据与置信度

- **高**：站点方日志、明确规则 ID、速率头、公开文档或可重复的单变量实验直接支持结论。
- **中**：多次可重复的相关性支持结论，但仍可能有认证、网络或应用故障解释。
- **低**：只依据服务商标识、单次状态码、脚本名称或社区经验推测。

每个判断至少记录一个替代解释。改变 User-Agent、出口、浏览器和速率等多个变量的实验无法可靠归因，应拆成单变量测试。

## 参考资料

- [RFC 9309：Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)
- [RFC 6585：429 Too Many Requests](https://www.rfc-editor.org/info/rfc6585/)
- [OWASP Bot Management and Anti-Automation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Bot_Management_and_Anti-Automation_Cheat_Sheet.html)
- [OWASP Automated Threats to Web Applications](https://owasp.org/www-project-automated-threats-to-web-applications/)
- [Cloudflare Bot Detection Engines](https://developers.cloudflare.com/bots/concepts/bot-detection-engines/)
- [Cloudflare JavaScript Detections](https://developers.cloudflare.com/cloudflare-challenges/challenge-types/javascript-detections/)
- [W3C WebDriver](https://www.w3.org/TR/webdriver/)
- [Sannysoft Antibot：Intoli tests + additions](https://bot.sannysoft.com/)
- [FPScanner：浏览器指纹与跨上下文检测项目](https://github.com/antoinevastel/fpscanner)
- [skills CLI：创建与发现技能](https://github.com/vercel-labs/skills)
