# 使用 Cockpit Tools 管理多个 Codex 账号

---

---

## 背景

* 白嫖了同学 1 个 gpt 号，在同学推荐下弄了 Cockpit Tools 管理 Codex 多账号，这里记录多账号的切换、聚合


## 下载 Cockpit Tools

* 这里用的同学推荐的 ai 多账号管理工具: <u>[Cockpit Tools](https://github.com/jlcodes99/cockpit-tools)</u>(驾驶舱工具)

![01-cockpit-tools.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/01-cockpit-tools.png)

* 来到 <u>[官方发布界面](https://github.com/jlcodes99/cockpit-tools/releases)</u>, 看到最新版, 点击它（的标题）进入详情界面
* 往下在 Assets 那一堆文件那里，看到一个类似 `Cockpit.Tools_1.6.9_x64-setup.exe` 的文件
* 只需要看准 `x64-setup.exe`, 这个就是 Windows 安装器, 下载下来
* 下载时会遇到 Edge 的安全询问，点击保存就行

![02-download-and-keep.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/02-download-and-keep.png)


## 安装 Cockpit Tools

* 启动安装器，除了设置安装位置，其他用默认就行了

![03-start-installation.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/03-start-installation.png)

![04-browse-installation-location.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/04-browse-installation-location.png)

![05-install.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/05-install.png)

![06-installation-finished.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/06-installation-finished.png)

![07-cockpit-tools-homepage.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/07-cockpit-tools-homepage.png)


## 账号认证

* 左侧侧边栏，点击来到 Codex 界面
* 点击 `+` 添加账号

![08-add-account.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/08-add-account.png)

* 选择 `OAuth 授权`

![09-browser-auth.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/09-browser-auth.png)

* 复制链接，用 Edge 普通窗口打开，认证自己的账号，认证成功后 `Cockpit Tools` 会有提示界面
* 然后再点击 `+` 添加账号 → `OAuth 授权` → 复制新的链接 → 放到 Edge 无痕浏览界面，或者单独的 Edge Profile 打开链接，用同学给的账号做认证
* 通常做好了 2 步认证、绑了手机认证器 app 的账号, 直接邮箱 + 密码 + 认证器的验证码就可以登录


## 基本使用

* 现在集齐了几个账号，它的最基础功能是切换账号
* 账号卡片的下面有一排图标，看到那个三角形，就是切换账号
* 点进去过后再点击 `切换并启动` 就可以切换账号、重启 Codex 桌面端
* 它应该是修改的 `C:\Users\用户名\.codex` 里面的认证文件

![10-switch-account.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/10-switch-account.png)

* 当然这个功能其实 cc-switch 也有, 可以把 Codex 订阅交给 ccswitch 管理、切换账号就行了(<u>[接入订阅的操作可见这篇文章](怎么把Codex订阅接到ClaudeCode.md)</u>)
* 于是就来到下面的[特别功能](#特别功能)


## 特别功能

* 还是看到这个工具的 Codex 界面
* 它第 1 个卡片是 `API 服务`, 看到它下面的一排图标
* 点击最左边那个文件夹图标 `添加账号`

![11-api-service.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/11-api-service.png)

* 把账号加进去

![12-add-accounts-to-api-service.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/12-add-accounts-to-api-service.png)

* 然后看到 `API 服务` 卡片下面的数据库图标 `服务面板`

![13-api-service-panel.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/13-api-service-panel.png)

* 右上角有个 `编辑自定义调度`
* 点进去把同学的号设为高优先级（数字更大），先用同学的额度，再用自己号的额度 [doge]
* 然后保存

![14-account-priority-settings.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/14-account-priority-settings.png)

* 然后看到 `API 服务` 卡片下面的三角形图标 `启动 API 服务`
* 点击启动，然后确认
* 发现它创建了 `Codex API Service` 模型供应商

![15-codex.png](/assets/images/技术教程类/AI博客系列/使用Cockpit-Tools管理多个Codex账号/15-codex.png)

* 使用时也确实先消耗高优先级的号，并且不需要切换账号
* 我的理解是它在本地创建一个额度池，额度来源是注入进去的每个账号，访问形式是本地 api 请求，1 个号榨干了就换下一个号的额度
* 可以当成本地中转站了哈哈


## 附

* 不过没用过 cc-switch 的 `聚合` 功能，应该可以把多个账号的多个模型聚合在一起
* 感觉上 cc-switch、cockpit-tools 也重合了不少，
* 不过前者 CLI、桌面端的账号都可以管理，但主要是固定在一个账号使用，后者感觉主要是聚合多个账号、变成自己的额度池，还是有些微差别
* 当然如果我只有 1 个账号，那我肯定老老实实 cc-switch
* 多个账号如果我蹬的不猛，切换频率不高，那也还是 cc-switch + claude-code 一个一个换账号了


