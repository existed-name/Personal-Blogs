# ChatGPT要手机验证怎么解决？

* 来自 <u>[知乎问题](https://www.zhihu.com/question/2085367839444284224)</u>
* 问题描述

```text
我想用原生的codex，我手机上是用谷歌账号登陆的，但是我在电脑上用谷歌账号还是要手机验证码，并且在电脑上的网页版也能登录，但是桌面应用要登录就要手机验证码
```

---

## 说明

* 默认读者已经装好了 Codex 桌面端, 如果没装的话可以参考 <u>[我的这篇GitHub博客](Codex桌面端安装.md)</u>(发在知乎上的被系统隐藏了，哭死(;´༎ຶД༎ຶ`) 
* 这里主要在电脑操作
* 然后思路大概有 2 种
  1. 把 Web 网页端的账号登录凭证写入到本地 codex 的配置文件里面, 直接保留登录状态
  2. 该手机号就手机号，找方法就行
  3. 不一定非要用 Codex，<u>[把 ChatGPT 订阅接入到 claude-code 用也行](怎么把Codex订阅接到ClaudeCode.md)</u> [doge]


## 先做账号安全设置

* 来到网页端
* 个人设置 → `账户安全与登录`

![01-account-safety.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/01-account-safety.png)

* `登录方式` → `通行密钥和安全密钥` 点进去, 用 Edge 浏览器自己的密码管理器创建 PassKey

![02-create-passkey.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/02-create-passkey.png)

* `登录方式` → 补一个登录密码
* `多因素身份验证` → `身份验证器应用` → 然后点击继续, 用手机上面的验证器（比如微软自己的）扫码绑定

![03-set-authenticator.png](/assets/images/技术教程类/AI博客系列/Codex桌面端安装/03-set-authenticator.png)

* 个人觉得，从安全角度考虑，免费套餐设置好了这些应该也可能跳过之后的手机号验证
* 可惜了我这个是在 Codex 桌面端已经通过了手机号验证后才想起来要弄安全设置，所以不确定如果先弄安全设置，直接进 Codex 桌面端会不会跳过手机号认证


## 安装配置 Cockpit-Tools

* 直接参考我的这篇博客吧: <u>[使用Cockpit-Tools管理多个Codex账号](使用Cockpit-Tools管理多个Codex账号.md)</u>
* 装好 Cockpit-Tools, 进行 ChatGPT 账号认证
* 认证后直接用 Cockpit-Tools 切换本地 Codex 桌面端为自己的账号，它会改写 codex 本地配置中的认证信息
* 然后重启 Codex 桌面端，理论上就保留了账号登录状态、可以跳过手机号


## 备用操作

* 其实一开始我就直接用的这个...
* 如果 Cockpit-Tools 的方法没有成功，考虑用解码平台，具体操作可参考 <u>[我之前写在GitHub的博客教程](Claude注册.md)</u> 以及网上的资料
* 其实手机号也不难，一般都是一个号用一次，然后用完这一次、之后也遇不到手机号验证的情况了，跨设备登录可能直接账号密码 + 认证器的安全码就能登录
* 如果要说手机号有风险、有数据安全问题，我觉得可能对普通人接触不到（当然我经验有限），不需要担心，最多就只用本地 Codex 桌面端，不开 Chat 就行了（其他设备登录账号可以看到普通 Chat 和 Work 模式，但看不到我在自己本地 Codex 上的操作）


## 其他方法

* 可以参考 <u>[哔站大佬的手机号验证教程](https://www.bilibili.com/video/BV12iyczkEVc/?share_source=copy_web&vd_source=043cbf9fed7a1099cc00e49137e0ff99&t=171)</u>
* 直接快进到 2:50 就行, 他分享了 2 个方法: 解码、用 GitHub 开源的插件把登录凭证写入本地配置（感觉还是 Cockpit-Tools 好一点）
* 也可以直接哔站找相关教程



