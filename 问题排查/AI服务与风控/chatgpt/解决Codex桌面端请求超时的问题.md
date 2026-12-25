# 解决Codex桌面端请求超时的问题

---

---


## 问题描述

* 如图

![01-request-timeout.png](../../../assets/images/%E9%97%AE%E9%A2%98%E6%8E%92%E6%9F%A5/AI%E6%9C%8D%E5%8A%A1%E4%B8%8E%E9%A3%8E%E6%8E%A7/chatgpt/%E8%A7%A3%E5%86%B3Codex%E6%A1%8C%E9%9D%A2%E7%AB%AF%E8%AF%B7%E6%B1%82%E8%B6%85%E6%97%B6%E7%9A%84%E9%97%AE%E9%A2%98/01-request-timeout.png)

* 详细的描述可见文章底部的[解决过程里面的提示词](#解决过程)


## 解决方法

* 在 `C:\Users\用户名\.codex` 补充一个 .env 环境变量配置文件
* 然后重启就好了
* 环境变量配置如下

```text
# Codex 环境变量配置（创建于 2026-12-22）
# 作用：让 Codex 的 Responses WebSocket 握手也经过本机 proxy （127.0.0.1:7897），
#       避免直连被 DNS 污染/SNI 阻断的 chatgpt.com 导致每轮 15 秒 × 5 次超时
# 说明：Codex 启动时由 dotenvy 加载本文件（已在上游源码 codex-rs/arg0 确认支持 # 注释），
#       修改后必须彻底退出并重启 ChatGPT/Codex 全部进程才会生效
# 注意：不要同时在 config.toml 的 [features] 中设置 respect_system_proxy = true，
#       否则 Windows 系统 proxy 关闭时该模式会解析为 Direct 并忽略本文件
# 注意：本文件只能覆盖 codex.exe 及其子进程，不覆盖 Electron 侧 durable WebSocket
# 说明：NO_PROXY 保留本地地址，避免本地服务/MCP 被送进 proxy
HTTP_PROXY=http://127.0.0.1:7897
HTTPS_PROXY=http://127.0.0.1:7897
ALL_PROXY=http://127.0.0.1:7897
NO_PROXY=localhost,127.0.0.1,::1
```


## 问题原因

* Codex/ChatGPT 工作模式用的 WebSocket 连接, 默认使用环境变量作为 proxy, 没设置环境变量、websocket 直连肯定访问不了 chatgpt
* 重试 5 次后改用 http 请求，就跟网页端聊天差不多了，从而能够正常访问


## 解决过程

* 我让 Codex 自己排查，然后查了一轮就不动了，要人工提醒继续下一轮以及按照它的要求做一些网络测试（但我感觉是正确的废话），并且感觉受限于框架、模型的特性，太拘束、稳重了
* 还好还有 claude-code 可以救火, 
* 这里是提示词

```markdown
## 问题描述

* ChatGPT/Codex 桌面端, 如果使用 ChatGPT Chat 模式, 就可以跟网页端一样丝滑的聊天 
* 但如果使用 ChatGPT 工作模式、Codex, 就会出现请求超时的问题 
* 通常是发一个信息, 然后一直显示 `正在思考`, 然后显示

正在重新连接5/5       # 这里通常重试 5 次才连上
request timed out


* 连上过后的会话大部分情况就比较通畅了, 不过过一段时间还是会这样

## 需求

* 需要你彻底排查 ChatGPT/Codex 桌面端的请求超时、多次请求才可以成功的问题
* 确定是我网络配置有问题、ChatGPT/Codex桌面端配置有问题、我系统有问题、还是其他问题,
* 然后总结有哪些解决方案

## 备注

* 你生成的工具脚本、过程记录报告文档放在[这个文件夹](...自定义的目录...) 里面

## 补充信息

* 切换网络（网线、WiFi/热点）没用
* 虚拟网卡没有用
* codex 配置文件 `C:\Users\用户名\.codex\config.toml`
```








