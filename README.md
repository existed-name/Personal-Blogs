<div align="center">
   
# 🌈Personal-Blogs🌞

<!-- 仓库动态 -->
<!-- LAST_COMMIT_BADGE -->
![Last Update](https://img.shields.io/badge/Last%20Update-2026--12--27-green?logo=github)
![Repo Size](https://img.shields.io/github/repo-size/existed-name/Personal-Blogs?color=blueviolet&logo=github)
![Stars](https://img.shields.io/github/stars/existed-name/Personal-Blogs?style=social&logo=github)<!-- 社交数据 -->

</div>

---

<details>
<summary><h2>10 月回归</h2></summary>

* 2026.6月后因为有事, 很长一段时间没再更新博客
* 8月中旬继续做[某外卖项目](https://github.com/existed-name/sky-takeout-backend), 到 2026-10-14, 把它上线, 按照习惯记录了下来
* 然而这次我终于决定继续发博客, 而不是用没时间作为借口(虽然好像确实有点)、把它们一直囤在本地见不得光
* 再回顾这几个月囤下的各种截图记录, 略微后悔没在当初及时整理成博客, 现在来还债吧
* 至于为什么想写博客, 我觉得是因为喜欢记录自己的变化(成长)、喜欢分享自己遇到的情况, 以及想把这些记忆持久化
* 好在过了几个月, 现在要更务实一点了, 可以看到我这下面的 README 以及知乎博客里面到处都有 emoji、并且刻意的思考文章结构、描述, 而现在大概直接开干、写出一篇结构松散、用词有漏洞，但还有点用的技术博客...
* 加油写吧

</details>


<details>
<summary><h2>推荐阅读</h2></summary>

1. AI 博客系列
    * [安装配置 Claude Code](/技术教程类/AI博客系列/ClaudeCode安装-CCSwitch配置.md)
    * [解决 Gemini 用不了的问题](/问题排查/AI服务与风控/Gemini)
    * [安装 Codex 桌面端](/技术教程类/AI博客系列/Codex桌面端安装.md)
    * [ChatGPT订阅](/技术教程类/AI博客系列/ChatGPT订阅.md)
    * [解决Codex桌面端请求超时的问题](/问题排查/AI服务与风控/chatgpt/解决Codex桌面端请求超时的问题.md)
2. 项目部署
    * [开通阿里云服务器并进行简单的上线](/技术教程类/云服务/云服务器/开通阿里云服务器并进行简单的部署.md)
    * [Linux部署SpringBoot项目](/技术教程类/项目部署/Linux部署SpringBoot项目.md)
3. 个人日记
    * [生活日记系列](/杂谈随笔&个人写作/日记随笔感想/大二下)

</details>


<details>
<summary><h2>快速浏览</h2></summary>

* 看到仓库首页, 那个绿色的 `<> Code` 按键下面有一个 `247 Commits`(数字可能变化)
* 这个是提交记录, 点进去可以看到提交历史, 就可以快速浏览近期更新的内容、看看有没有自己感兴趣的

![01-check-commits.png](assets/images/仓库首页/快速浏览/01-check-commits.png)

* 点击自己感兴趣的 commit，看到那里面的修改内容

![02-commit-history.png](assets/images/仓库首页/快速浏览/02-commit-history.png)

* 在 .md 文档那一栏，右边，点击文件图标 `Display the rich diff`, 就可以直接看文档了

![03-display.png](assets/images/仓库首页/快速浏览/03-display.png)

</details>


<details>
<summary>
<h2>🌟 仓库简介</h2>
</summary>

1. 本仓库建于 2026/1/1，存放本人 2025/12/31 及之后的博客，相当于一个备份📕
   
2. 博客目录结构
    * 目前的分类有`技术探索&评测`、`技术教程类`、`数据结构与算法刷题`、`杂谈随笔&个人写作`、`问题排查`、`项目分享类`，后续会逐篇更新💪、增加成员📃
   
    ```text
    # 原来 Windows 命令行输入 tree 可以拿到文件夹结构树, tree /f 可以精确到单个文件
    Personal-Blogs
    ├─assets
    │  └─images                         # 图片
    │
    ├─技术探索&评测                       # 记录一些技术学习探索过程
    │  └─AI
    │    └─Prompt
    │
    ├─技术教程类
    │  ├─AI博客系列                       # 网页端 AI 注册、Agent 安装配置
    │  ├─云服务
    │  │  ├─云服务器                      # 阿里云 ECS
    │  │  └─对象存储服务                   # 阿里云 OSS
    │  ├─基础设施-中间件
    │  │  ├─mysql
    │  │  ├─Nginx
    │  │  └─redis
    │  ├─开发工具&插件
    │  │  ├─ApiFox
    │  │  ├─DataGrip博客系列
    │  │  ├─Git
    │  │  ├─IDEA
    │  │  ├─PageHelper
    │  │  └─内网穿透
    │  │      ├─Cpolar
    │  │      └─ngrok
    │  ├─框架使用
    │  │  └─MyBatis
    │  ├─运行环境
    │  │  ├─Java
    │  │  └─Node.js
    │  ├─项目打包
    │  └─项目部署
    │
    ├─数据结构与算法刷题
    │  └─SQL
    │
    ├─杂谈随笔&个人写作
    │  ├─复盘总结
    │  ├─日记随笔感想             # 记录各种生活日记
    │  └─读书笔记
    │
    ├─问题排查
    │  ├─AI服务与风控
    │  │  └─Gemini              # 解决 Gemini 登录异常( Something Went Wrong, 不支持国家... )
    │  ├─安全防护
    │  │  └─SQL注入
    │  ├─开发工具与IDE
    │  │  ├─DataGrip
    │  │  ├─IDEA
    │  │  │  ├─Maven项目配置
    │  │  │  └─文件编码
    │  │  └─Version-Control
    │  │      ├─Git
    │  │      └─GitHub
    │  ├─操作系统与硬件
    │  │  ├─Windows
    │  │  └─机械革命
    │  ├─框架与中间件
    │  │  └─MyBatis
    │  └─网络与代理
    │      └─Clash
    │
    └─项目分享类
    ```

3. 👉 [我的知乎博客](https://www.zhihu.com/people/14-94-73-44) 👈 

4. **如果你觉得博客不错的话，请给颗 Star⭐ 吧，感谢你的支持🤗**

</details> 


<details>
<summary>
<h2>😅 尴尬的起因</h2>
</summary>

1. 想注册Claude，帮我写论文/报告，顺便记录了[注册过程](技术教程类/AI博客系列/Claude注册.md)（包含虚拟手机号平台使用）  

2. 在[知乎](https://zhuanlan.zhihu.com/p/1989809158514566364)上发个博客，结果因为违规被删了😵——涉及到了梯子🪜  
![知乎审核](/assets/images/仓库首页/起因/ZhiHuReview.png)  
申诉后还是违规……
![知乎申诉](/assets/images/仓库首页/起因/ZhiHuAppeal.png)  

3. [CSDN](https://mp.csdn.net/mp_blog/creation/editor/156490256)也没过审核😶  
![CSDN审核](/assets/images/仓库首页/起因/CSDNReview.png)

4. 博客园写博客还要申请🥹  
![博客园](/assets/images/仓库首页/起因/cnBlogsCom.png)

5. 其他的社区也懒得去看了，总是难逃审核的😇

6. 自己觉得搭网站麻烦，但辛苦整理的经历经验总得找个地方放一放。于是干脆就放仓库里了——不只是放那些“违规”的博客（捂脸），更是帮我之后的博客做个备份（至于之前的博客就懒得搬运过来了~~~)

</details> 


<details>
<summary>
<h2>🎖 纪念</h2>
</summary>

1. 我的**第1个正式仓库**: <u>[Java健康计算器](https://github.com/existed-name/Java-Health-Calculator)</u>😊(第1个非正式仓库是用来测试各种操作的)， 建于 2025/7/17

2. 2025/9/3 一时兴起，把之前的一些C语言程序翻出来，建了**1堆仓库**，反正有啥都往仓库里面甩😄建仓就完了

3. 2026/2/3 建仓: <u>[课程评价收割机🚀](https://github.com/existed-name/Course-Evaluation-AutoFiller)</u>，第1次弄比较"高端"的仓库🥰——有徽章/logo、有各种emoji、有Release、有折叠段落……

4. 2026/2/15 进来后发现了人生中的的**第1颗star**, 高兴坏了🥳
   ![](/assets/images/仓库首页/纪念/01-MyFirstStar.png "")
   (以前都是自娱自乐, 自己给自己star🤣)

5. 2026/3/14 发现昨天竟然有了**1个 follower**, 也还是昨天, <u>[知乎账号](https://www.zhihu.com/people/14-94-73-44)</u>突破 100 followers, 感谢大家的关注、鼓励🤗
   ![](/assets/images/仓库首页/纪念/02-MyFirstFollower.png)  
   继续努力✊~~~

</details> 
