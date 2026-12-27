# 怎么把Codex订阅接到ClaudeCode

---

---

## 背景

* <u>[上次安装了 ChatGPT/Codex 的桌面端](Codex桌面端安装.md)</u>, 但不太习惯桌面端的 GUI, 还是想回归 claude-code 的 CLI 风格
* 但又不想单独装 Codex CLI，而且 claude-code 用习惯了
* 于是就想办法，怎么不浪费 ChatGPT 额度的前提下，又可以用 claude-code
* 于是问 AI，知道可以让 ccswitch 通过 ChatGPT 账号认证，在 cc 里面使用 ChatGPT 套餐
* 这里记录了操作步骤


## 安装 cc-switch

* 如果没有装的同学就去<u>[ccswitch 官网](https://ccswitch.io/zh/download)</u>装
* 已经安装的同学可以更新到新版，获取一些新功能、bug 修复, 我这里用的 2026.12.21 发布的 v4.0.60 版本（跟 v3 的 UI 有差别，但不太大）
* 话说 cc-switch 更新好频繁，两三天一更（更不用说 claude-code 各种 harness 的更新速度了）

![01-download-ccswitch.png](../../assets/images/%E6%8A%80%E6%9C%AF%E6%95%99%E7%A8%8B%E7%B1%BB/AI%E5%8D%9A%E5%AE%A2%E7%B3%BB%E5%88%97/%E6%80%8E%E4%B9%88%E6%8A%8ACodex%E8%AE%A2%E9%98%85%E6%8E%A5%E5%88%B0ClaudeCode/01-download-ccswitch.png)


## 配置操作

* 去浏览器，登录自己的 ChatGPT，提前留下登录状态
* 然后去 ccswitch, 找到左下角的 `授权中心`, 看到 ChatGPT 那一栏，点击 `添加账号`
* 它会自动来到浏览器，然后使用自己的 ChatGPT 账号完成认证（我这里没有弹安全检验之类的，点击确认就好了）

![02-ccswitch-auth-center.png](../../assets/images/%E6%8A%80%E6%9C%AF%E6%95%99%E7%A8%8B%E7%B1%BB/AI%E5%8D%9A%E5%AE%A2%E7%B3%BB%E5%88%97/%E6%80%8E%E4%B9%88%E6%8A%8ACodex%E8%AE%A2%E9%98%85%E6%8E%A5%E5%88%B0ClaudeCode/02-ccswitch-auth-center.png)

* 然后在 ccswitch 左上角，点击 `Claude Code`, 来到它的供应商列表，点击上方的 `添加供应商`
* 选择 `账号登录 - Codex - 用 ChatGPT 账号登录`

![03-add-supplier.png](../../assets/images/%E6%8A%80%E6%9C%AF%E6%95%99%E7%A8%8B%E7%B1%BB/AI%E5%8D%9A%E5%AE%A2%E7%B3%BB%E5%88%97/%E6%80%8E%E4%B9%88%E6%8A%8ACodex%E8%AE%A2%E9%98%85%E6%8E%A5%E5%88%B0ClaudeCode/03-add-supplier.png)

* 然后用它配好的默认配置就行

![04-supplier-config.png](../../assets/images/%E6%8A%80%E6%9C%AF%E6%95%99%E7%A8%8B%E7%B1%BB/AI%E5%8D%9A%E5%AE%A2%E7%B3%BB%E5%88%97/%E6%80%8E%E4%B9%88%E6%8A%8ACodex%E8%AE%A2%E9%98%85%E6%8E%A5%E5%88%B0ClaudeCode/04-supplier-config.png)

* 点击切换到 codex 供应商，对应这里的开启路由，把 claude-code 的请求路由到 ChatGPT 账号

![05-route-to-codex.png](../../assets/images/%E6%8A%80%E6%9C%AF%E6%95%99%E7%A8%8B%E7%B1%BB/AI%E5%8D%9A%E5%AE%A2%E7%B3%BB%E5%88%97/%E6%80%8E%E4%B9%88%E6%8A%8ACodex%E8%AE%A2%E9%98%85%E6%8E%A5%E5%88%B0ClaudeCode/05-route-to-codex.png)


## 测试

* 打开 claude-code
* 目前免费账号只支持 gpt-6-luna 和 gpt-5.6-luna, 所以如果把模型设为其他模型会拒绝响应
* 在供应商配置那里改回来就好，之后升级订阅就可以换其他模型

![06-test.png](../../assets/images/%E6%8A%80%E6%9C%AF%E6%95%99%E7%A8%8B%E7%B1%BB/AI%E5%8D%9A%E5%AE%A2%E7%B3%BB%E5%88%97/%E6%80%8E%E4%B9%88%E6%8A%8ACodex%E8%AE%A2%E9%98%85%E6%8E%A5%E5%88%B0ClaudeCode/06-test.png)


## 附

* 我发现我不需要什么操作，普通网络就可以使用 claude-code 访问 ChatGPT 订阅
* 于是我问 ai，他说 ccswitch 用了反代，帮我接管了请求转发
* 我一想，反代啊，那最好是不要封我号😅（虽然目前只是 Free）
* 另外，我感觉额度明显比 codex 桌面端消耗更快了, 对话 1 ~ 2 次额度减少 1 %... 
* 可能是 cc 的系统提示词比较多吧...


## 更新-1-额度查询失败

* 问题现象: 
  - 之前已经在 cc-switch 认证了 Codex 账号, 并且正常使用了一段时间的 claude-code( gpt 作为模型 ), 
  - 但突然间 `claude-code` 面板的 `Codex` 账号卡片额度查询失败, 认证中心也显式登录失败

![07-quota-select-failed.png](/assets/images/技术教程类/AI博客系列/怎么把Codex订阅接到ClaudeCode/07-quota-select-failed.png)

* 解决操作如下
  - 检查网络、刷新网络, 重新尝试从 cc-switch 查询额度 
  - 不行的话, 重启 cc-switch 让它重新使用刷新后的网络就好了(甚至都不用开梯子)

