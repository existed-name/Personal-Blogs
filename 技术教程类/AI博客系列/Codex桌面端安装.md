# Codex桌面端安装

---

---

## 说明

* 5 月份做了 <u>[ClaudeCode安装 + CCSwitch配置](ClaudeCode安装-CCSwitch配置.md)</u>
* 现在 12 月了, 到处都是 Agent, 同学电脑上也是一堆豆包、WorkBuddy、DSH, 于是干脆也弄一个桌面端的来玩玩儿
* 这里记录了 ChatGPT / Codex 桌面端的安装操作
* 建议安装之前准备一个 AI 桌面端软件或者 CLI( 命令行界面 ), 用来救火, 出问题了比网页端一轮一轮聊天快一点解决
* 注: 我这里没有装 CodexCLI, 直接装的桌面端, 想装 CLI 的同学可以参考其他教程、以及 CCSwitch 自带的一键安装


## ChatGPT 账号安全设置

* 来到网页端
* 个人设置 → `账户安全与登录`

![01-account-safety.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/01-account-safety.png)

* `登录方式` → `通行密钥和安全密钥` 点进去, 用 Edge 浏览器自己的密码管理器创建 PassKey

![02-create-passkey.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/02-create-passkey.png)

* `登录方式` → 补一个登录密码
* `多因素身份验证` → `身份验证器应用` → 然后点击继续, 用手机上面的验证器（比如微软自己的）扫码绑定

![03-set-authenticator.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/03-set-authenticator.png)

* 个人觉得，从安全角度考虑，免费套餐设置好了这些应该也可能跳过之后的手机号验证
* 可惜了我这个是在手机号验证后才想起来要弄安全设置，所以不确定如果先弄安全设置、之后会不会轻松点


## 安装位置

* win + i 打开系统设置 → 搜索 `存储` → 来到 `系统-存储-保存新内容的地方`
* 看到 `新的应用将保存到` ，改为 C 盘，避免安装后可能的不兼容或者奇奇怪怪的事情
* 看了看网上各个博客，跑通后再迁移到 D 盘好像也可能有问题，所以就一直留在 C 盘吧

![04-storage-settings.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/04-storage-settings.png)


## 微软商店安装

* 比较坑的一点是 ChatGPT/Codex Windows 桌面端是通过微软商店下载的
* **使用国内网络环境**，在微软商店（Microsoft Store）搜索 codex，看到一个叫做 `ChatGPT` 的软件，但没有 Codex
* 这是因为 OpenAI 把 ChatGPT 桌面端、Codex 桌面端合并在一起了, 直接下载它就行

![05-microsoft-store-chatgpt-app.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/05-microsoft-store-chatgpt-app.png)

* 注意安装过程中可能遇到奇奇怪怪的报错
* 比如我最开始是设置安装到 D 盘，然后下载、重试了 3 次，都在安装时报错 `0x80073CF9`
* win + r 输入 `wsreset.exe` 清理微软商店缓存也没用
* 让 claude-code 跑了几次、没看懂他的原因描述, 但推测可能是 C、D 盘的差异导致安装失败
* 然后我切换到 C 盘, 再次尝试下载的时候，它又报错 `0X80190194`, claude-code 排查说是 Microsoft Store 的包地址返回 `HTTP 404 / BlobNotFound`, 顺着下载链接访问不到东西
* 后来我猜，可能是我那段时间（北京时间 12.13 7:30 左右) 刚好微软 / OpenAI 更新，把旧链接下架了
* 于是不得不考虑[在线链接的下载方式](#从可靠的第-3-方下载-msix-安装包)


## 官方安装(该章节可跳过)

* 建议跳过该章节阅读, 这里只做一个记录
* 使用大陆外的网络环境，去<u>[官网下载界面](https://chatgpt.com/zh-Hans-CN/codex/)</u>

![06-codex-official-website.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/06-codex-official-website.png)

* 下载的安装器会引导使用微软商店下载，所以不如直接去微软商店

![07-redirect-to-microsoft-store.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/07-redirect-to-microsoft-store.png)


## 从可靠的第 3 方下载 MSIX 安装包

* 来到微软商店 app 下载链接生成器: <u>https://store.rg-adguard.net/</u>
* 这个其实是第 3 方服务，不是微软官方，但下载链接是微软商店官方的
* 有一说一，它用国外网络访问的话没有广告, 但国内访问有广告
* 搜索栏左侧改为 ProductId，输入 ChatGPT/Codex 的产品号 `9PLM9XGG6VKS` ，右侧选择默认的 RP( Release Preview ) 或者 Retail( 零售稳定版 ), 然后点击 `✓` 查询

![08-download-msix-online.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/08-download-msix-online.png)

* 列表有一个类似 `OpenAI.Codex_26.1209.4107.0_x64__2p2nqsd0c76g0.msix` 的东西
* 点击下载他，浏览器完成下载时会提示安全风险, 直接点击 `Keep` 保留这个文件

![09-keep-it-anyway.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/09-keep-it-anyway.png)

* 在 PowerShell( 命令行直接输入 powershell 就可以进去 )做基础检查

```shell
# 这里换成自己的 MSIX 路径
$file = "D:\Users\Programming\Agent\Codex\OpenAI.Codex_26.1209.4107.0_x64__2p2nqsd0c76g0.msix"

# 检查文件大小, 它这里输出的是字节数, 除以 1024 换成 MB
Get-Item $file | Select-Object Name, Length

# 计算 SHA-1, 看看跟网站上面的是否一致
Get-FileHash $file -Algorithm SHA1

# 检查数字签名, 输出: Valid、签名已通过验证
Get-AuthenticodeSignature $file |
    Format-List Status, StatusMessage, SignerCertificate
```

* gpt 太谨慎了, 还带着我额外做了 2 次检查, 这里就不再列出额外的命令了, 可以让自己的 agent 跑一跑检查


## 运行 MSIX 安装包

* 然后双击刚刚下载下来的 `OpenAI.Codex_26.1209.4107.0_x64__2p2nqsd0c76g0.Msix`
* 微软自己的安装工具会识别这个安装包，然后自动注册、装到 C 盘, 就跟微软商店安装的效果差不多

![10-start-installation.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/10-start-installation.png)

* 点击 `以管理员身份重启`, 就会自动用管理员身份重开、安装


## 登录认证

* 检查网络
* 我这里 Edge 已经打开登录了 ChatGPT 网页端, 桌面端识别到了, 直接登录自己的账号

![11-login.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/11-login.png)

* 邮箱验证码

![12-email-verification.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/12-email-verification.png)

* 如果做了[账号安全设置](#chatgpt-账号安全设置)还是遇到了手机号验证, 那可是因为免费套餐的局限吧(虽然我这里是事先没做安全设置、事后才补上)

![13-sms-verification.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/13-sms-verification.png)

* 手机号验证可参考<u>[之前注册Claude的教程](Claude注册.md#2步骤)</u>

![14-sms-platform.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/14-sms-platform.png)

* 完成登录认证，桌面端进去，有个个性化设置，跳过就行

![15-skip-customization.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/15-skip-customization.png)


## 基础设置

* 个人设置 → 应用 → 常规
* `权限` 那里用的默认权限，没开 `完整访问权限`， 以后需要的时候打开

![16-settings-general-permission.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/16-settings-general-permission.png)

* 如果打开 `完整访问权限`，可以看到, ChatGPT 工作模式 / Codex 输入框的 `请求批准` 那里多了一个 `完全访问权限`

![17-request-permission-option.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/17-request-permission-option.png)

* 回到 `常规` 设置

![18-settings-general.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/18-settings-general.png)

* `集成终端 Shell   选择要在集成终端中打开的 Shell`: 
  - 这个不是指定 Agent 用的终端、而是我从 Codex 打开的终端, 
  - 在 Codex 桌面端右上角有一个 `标签页`，里面可以打开终端, 用默认的 PowerShell 或者 GitBash 都可以

![19-codex-terminal.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/19-codex-terminal.png)

* `项目外聊天文件夹  选择项目外新建聊天的文件存储位置`, 默认在 `C:\Users\用户名\Documents\Codex`, 可以改成自定义目录
* `压缩较早的本地聊天历史记录，以节省磁盘空间。重启ChatGPT后更改生效。`: 这个我关掉了，因为我偏向旧的聊天原样保存、不要的话直接删了, 看个人情况要不要关
* `可用推理级别`: 5 个都勾上，low/medium/high/xhigh/max
* `应用语言  选择菜单和控件的显示语言`: 默认是 `自动检测`（OpenAI早就知道我不是歪果仁）, 可以根据个人习惯改为英语, 不过其实 claude-code 的英文命令也可以在这边复用
* `在空闲时更新应用  在电脑空闲时重启应用，以安装更新`: 我关了，之后有更新就手动重启吧, 另外下载更新其实是微软商店自动做的, 需要的话也可以让 ai 帮看一下禁用更新

* `显示上下文使用情况  查看当前聊天距离上下文上限还有多少空间`: 
  - 这个可以打开，方便看上下文用量，效果如图，
  - 当然也可以 `/status` 查看上下文

![20-context.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/20-context.png)

* `后续消息处理方式`: 这里我选的排队，应该类似 claude-code 的发送消息、消息排队等待处理, 然后排队中的消息按 `ctrl + enter` 强制发送（话说之前好像是 `ctrl + x + ctrl + s` 强制发送）
* 然后它的配置文件在 `"C:\Users\用户名\.codex\config.toml"`, 应该类似 claude-code 的 `settings.json`
* 因为我这里主要是体验，所以就没有在去折腾 api key 了, claude-code + ccswitch 也够用了, 想要改 api key 的同学可以参考网上的资料改一改 api 配置


## 小小的测试一波

* 免费套餐， gpt-6-luna, effort = low
* 先看看能不能用命令行、看系统环境、读写文件
* 然后发现 Codex 桌面端好像不太能用 git bash, 主要用 PowerShell, 可能是因为没有专门装 CodexCLI, 对命令行操作不太行
* 另外发现 Codex 桌面端，按住 Ctrl + 鼠标单机某个会话，可以弹出新的对话窗口（方便切换界面吧
* 离开界面的时候他这个通知窗口感觉挺好的

![21-task-finish-notification.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/21-task-finish-notification.png)

* 做一个小界面看看，要求也不高，看看开发能力、git bash调用/命令行调用、git 记录能力、审美，
* 话说这网页端 GPT 生成的提示词怎么这么详细

```markdown
请在当前工作区内，自主设计并开发一个精致的静态前端小项目。

这次测试主要考察你的实际开发能力、命令行工具调用能力、Git 操作能力和 UI/UX 审美。不要只输出方案，请直接完成项目。

### 一、项目要求

主题自由发挥，但需要有一定创意。

开发一个具有现代设计感的静态网站，要求：
- 视觉设计精致，有明确的设计语言。
- 布局合理，排版、字体、颜色、间距协调。
- 具有良好的响应式体验，兼容桌面端和移动端。
- 有适当的交互效果，不能只是静态图片或纯文字。
- 不依赖后端服务。
- 优先使用原生 HTML、CSS、JavaScript，也可以根据实际需要选择轻量级技术方案。
- 不要为了展示技术而过度设计。

### 二、开发要求

1. 自主规划项目结构。
2. 实际创建项目文件，不要只在回复中展示代码。
3. 编写完整、可运行的前端页面。
4. 实现必要的交互功能。
5. 检查代码质量，修复明显问题。
6. 提供清晰的 README，说明项目特点、启动方式和技术选型。

### 三、命令行与环境测试

请尽可能使用当前环境中的命令行工具完成开发工作。

特别关注：
- 尝试通过 Git Bash 执行常规命令。
- 使用 `pwd`、`ls`、`git --version`、`node --version` 等命令检查环境。
- 根据实际情况使用 npm 或其他必要工具。
- 不要仅仅因为某条命令失败就放弃，可以分析原因并采用合理替代方案。
- 如需调用 PowerShell 或 CMD，请明确区分实际使用的 Shell。

如果 Git Bash 无法通过 Agent 内部执行器启动，请如实记录，不要通过修改系统配置、关闭沙箱或绕过安全机制来解决。

### 四、Git 版本管理测试

请使用当前项目目录初始化 Git 仓库，并完成合理的版本管理：

1. 初始化 Git 仓库。
2. 创建合理的 `.gitignore`。
3. 完成第一次提交。
4. 在开发过程中至少进行一次有意义的后续修改。
5. 再完成一次提交。
6. 检查 `git status`、`git log` 和提交记录。

不要修改项目目录之外的 Git 配置，也不要操作其他已有仓库。

### 五、质量检查

完成后：
- 检查 HTML、CSS、JavaScript 是否存在明显错误。
- 尽可能运行必要的检查命令。
- 确认项目可以正常启动。
- 如果条件允许，使用浏览器预览并检查实际视觉效果。
- 修复发现的问题。

### 六、最终汇报

完成后，请简要汇报：

1. 项目主题和设计思路。
2. 使用的技术栈。
3. 创建的主要文件。
4. 实际使用了哪些 Shell 和命令行工具。
5. Git Bash 是否成功调用，失败时具体原因。
6. Git 提交次数、提交记录及当前工作区状态。
7. 完成了哪些测试。
8. 目前还存在哪些问题。

请自主发挥，不必等待我确认设计方案。重点是交付一个真正可以运行、具有良好视觉效果的小作品。
```

* 请求权限的话选 `帮我批准` 让他自己操作
* 用 `请求批准` 的话，离开桌面端界面，也会有通知提示

![22-request-permission-notification.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/22-request-permission-notification.png)

* 界面效果感觉也还行（看个人标准以及其他模型的体验了）, 再让他自己小小优化了一下

![23-codex-test-page01.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/23-codex-test-page01.png)

![24-codex-test-page02.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/24-codex-test-page02.png)

* 不过没有特别说明，并且是从 0 开始造、没有模仿对象的话，他不会写代码注释
* 并且 commit message 也默认英文(当然不算错, 看团队要求), 没有 `type(scope): ` 的格式

```shell
# git log --oneline
6dc8cd1 (HEAD -> main) Add readable field note details
34b4ad2 Improve tablet hero layout
333a019 Persist saved field notes
f8be6cc Build Tidal Archive landing page
```

* 2 个 codex 会话, 1 个用来测试了本地环境、命令, 上下文用了 27K, 1 个写点界面、测试, 上下文用了 84K, 累计用了 110K 上下文, 实际 token 消耗应该是它的好几倍
* 额度的话，因为是免费套餐，看不到用了多少 token，只知道月额度消耗了 5 %, 那么至少 110K = 5 % => 1 % = 22K => 1 个月 22K * 100 = 2M => 可能免费套餐也才几百万/千万 token 出头
* 先用来做做简单的事情，写代码跑命令还是交给 claude-code 或者类似的 CLI, 之后熟悉了操作再看看套餐
* 那么我应该可以当作 豆包桌面端 把模型换成了 gpt [doge]

发现知乎可以输入 `[doge]` 然后空格变成狗头 


## 炸了

* 用桌面端的过程中微软自动给我更了新，不知道是不是这个原因
* 我完全退出桌面端过后，就进不去了（按 win 键 → 开始菜单 → ChatGPT）
* 还试了 win + r → 输入 `shell:AppsFolder` → 点击 `ChatGPT`
* 以及从微软商店，打开 ChatGPT
* 发现都进不去

![25-codex-app-start-failed-01.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/25-codex-app-start-failed-01.png)

* 然后重启 2 次电脑，发现依然进不去，不过这里的版本号倒是从 4107 变成了 5187

![26-codex-app-start-failed-02.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/26-codex-app-start-failed-02.png)

* 尝试修复应用: 系统设置 → 已安装的应用 → ChatGPT → 先在任务管理器（ctrl + shift + esc)把 ChatGPT 进程停止（通常只有 1 个 `codex-windows-sandbox-service.exe` 沙箱服务） → 然后点击修复

![27-repair-app.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/27-repair-app.png)

* 好消息: 系统进行了修复
* 坏消息: 没修好
* 并且很坑的是我发现命令行的画风变成了管理员命令行的远古画风
* 类似这张图左边 vs 右边

![28-cmd-style-comparison.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/28-cmd-style-comparison.png)

* 然后交给 claude-code 排查
* ...
* gpt-6.2-sol 可能太谨慎了, 一直排查奇奇怪怪的边界然后中转站延迟又有点高，人都麻了
* （不过还是有进展，比如用 ProcMon 追踪了一些进程启动情况）
* 于是换成鲸鱼，再多开点 Agent, 最后修好、并且重启电脑也正常
* 大致操作是 Agent 启动 ProcMon 用来跟踪进程启动情况，然后尝试启动出问题的进程、应该没问题的进程（作为对照）
* 记录启动情况，提取日志、命令，然后发现缺少了一些权限
* 进而发现 ACL（Access Control List访问控制列表）缺失 `NT AUTHORITY\SYSTEM` 系统权限
* 再探索，发现 `C:\Users\<用户>\AppData\Local` 的 `Packages, Microsoft, Programs` 以及其他包缺失权限
* 让 ai 做个备份，然后修改 ACL 补充权限, 就可以正常访问 ChatGPT 桌面端、命令行了

```shell
# 用 PowerShell 检查权限
(Get-Acl "$env:LOCALAPPDATA\Packages").AreAccessRulesProtected   # 应为 False
icacls "$env:LOCALAPPDATA\Packages"                              # 应看到 NT AUTHORITY\SYSTEM
```

* `"C:\Users\CodexSandboxOffline"` 和 `CodexSandboxOnline` 是 codex 沙箱, 不确定是不是它安装、更新的时候改动了文件夹权限
* 当然也可能是我电脑抽风了，刚好装 ChatGPT 把问题爆出来了


---




