# 你好，我是温硕勋 👋

[English](https://github.com/Waldo0926) · **中文**

<p align="center">
  <a href="https://www.monash.edu.my/"><img src="https://img.shields.io/badge/Monash%20University-%E8%AE%A1%E7%AE%97%E6%9C%BA%E7%A7%91%E5%AD%A6-7c3aed?style=for-the-badge" alt="Monash University 计算机科学" /></a>
  <a href="https://www.monash.edu.my/study/why/our-world-university-rankings"><img src="https://img.shields.io/badge/QS%20%E4%B8%96%E7%95%8C%E6%8E%92%E5%90%8D-%E7%AC%AC%2031%20%282027%29-eab308?style=for-the-badge" alt="QS 世界排名 第 31 (2027)" /></a>
  <a href="https://github.com/Waldo0926"><img src="https://img.shields.io/badge/%E5%B8%B8%E9%A9%BB-%E9%A9%AC%E6%9D%A5%E8%A5%BF%E4%BA%9A%20%2F%20%E4%B8%AD%E5%9B%BD-2563eb?style=for-the-badge" alt="常驻 马来西亚 / 中国" /></a>
</p>

在 Monash University莫纳什大学读计算机科学（算法与软件方向）。平时做学生工具、后端、安全项目，也折腾 Linux 服务器。其他仓库还有算法、数据、网络和早期课程实验。

开发过程、遇到的问题和解决办法写在[我的博客](https://blog.secureview.tech/zh/)；想把公开项目一次看完，可以去[项目归档](https://blog.secureview.tech/zh/projects/)。

## 精选项目

<p align="center">
  <a href="https://github.com/Waldo0926/monash-hub"><img src="./assets/profile-cards/zh/monash-hub.svg?v=5" width="47%" alt="Monash Hub" /></a>
  <a href="https://github.com/Waldo0926/SecureView"><img src="./assets/profile-cards/zh/secureview.svg?v=4" width="47%" alt="SecureView" /></a>
  <br /><br />
  <a href="https://github.com/Waldo0926/monash-study-kit"><img src="./assets/profile-cards/zh/monash-study-kit.svg?v=7" width="47%" alt="Monash Study Kit" /></a>
  <a href="https://github.com/Waldo0926/wechat-bot"><img src="./assets/profile-cards/zh/mumguide-wechat-bot.svg?v=3" width="47%" alt="马莫百科问答机器人" /></a>
  <br /><br />
  <a href="https://github.com/Waldo0926/quotegate"><img src="./assets/profile-cards/zh/quotegate.svg?v=1" width="47%" alt="quotegate" /></a>
  <a href="https://github.com/Waldo0926/isolated-local-ai-gateway"><img src="./assets/profile-cards/zh/isolated-local-ai-gateway.svg?v=3" width="47%" alt="独立本地大模型网关" /></a>
  <br /><br />
  <a href="https://github.com/Waldo0926/personal-infra-dr-suite"><img src="./assets/profile-cards/zh/personal-infra-dr-suite.svg?v=2" width="47%" alt="个人跨机房灾备套件" /></a>
  <a href="https://github.com/Waldo0926/monash-attendance-reminder"><img src="./assets/profile-cards/zh/attendance-helper.svg?v=2" width="47%" alt="Monash 签到助手" /></a>
</p>

<details>
<summary><strong>展开查看各项目详情、在线链接与发布包</strong></summary>
<br />

- **[Monash Hub](https://monashhub.secureview.tech)**：查课程、排学位计划、算 WAM/GPA，还有重要日期、马来西亚学费和带出处的官方资料（[代码](https://github.com/Waldo0926/monash-hub)）
- **[SecureView](https://github.com/Waldo0926/SecureView)**：我们四人毕业设计的加密文件分享平台，含浏览器端加密、完整性校验、只读安全 Agent 与审计链（[网站](https://secureview.tech)，[团队仓库](https://github.com/jsonrar/fyp-secure-file-platform)）
- **[Monash Study Kit](https://github.com/Waldo0926/monash-study-kit)**：已发布到 [PyPI](https://pypi.org/project/monash-study-kit/)，让 AI 软件读你自己的 Moodle、Ed 与 OnTrack/Doubtfire，支持全文搜索、按Token预算打包课程上下文（含 `<untrusted_content>` 数据边界）、整门课资料导出、`monash connect hermes` 和 `monash semester` `.ics` 视图；本地资料库鉴权（`1.23`）、学校邮箱、考勤与 OnTrack 写入均为可选且写入前先确认（[指南](https://docs.secureview.tech/zh-cn/study-kit/)）
- **[马莫百科问答机器人](https://github.com/Waldo0926/wechat-bot)**：在微信、公众号和 Monash Hub 网页上回答学生问题并附来源，含投机检索、远程 GPU 重排与只摘原文核验
- **[quotegate](https://github.com/Waldo0926/quotegate)**：从马莫百科问答机器人拆出的零依赖 Python 库（已上架 [PyPI](https://pypi.org/project/quotegate/)），强制大模型只输出原句引用并用代码逐字校验
- **[独立本地大模型网关](https://github.com/Waldo0926/isolated-local-ai-gateway)**：用户级隔离 Ollama、20 GB 显存 11 模型实测、空闲自动释放的 `bge-m3`/重排 GPU 微服务与无 Shell 反向 SSH 隧道
- **[个人跨机房灾备套件](https://github.com/Waldo0926/personal-infra-dr-suite)**：拉取式 3-2-1 异地 PostgreSQL 与 SQLite 在线快照备份、gzip 与完整性校验、Uptime Kuma、Immich 与 GitHub 冷备模板
- **[Monash 签到助手](https://github.com/Waldo0926/monash-attendance-reminder)**：通过本地 OCR 查签到码，学生自行确认提交，已上架 [Chrome 应用商店](https://chromewebstore.google.com/detail/monash-attendance-helper/mnbkcmgkjmfngcifndchaidndhdfafcd?hl=zh-CN)

</details>

**[读博客](https://blog.secureview.tech/zh/)** · **[看全部项目](https://blog.secureview.tech/zh/projects/)** · **[学生工具指南](https://docs.secureview.tech/zh-cn/)** · **[Monash Study Kit (PyPI)](https://pypi.org/project/monash-study-kit/)** · **[quotegate (PyPI)](https://pypi.org/project/quotegate/)** · **[网站运行状态](https://waldo0926.github.io/uptime/)**

## 更多项目

### 项目方向总览

<p align="center">
  <img src="./assets/profile-overview/project-landscape-zh.svg?v=11" width="100%" alt="项目方向总览" />
</p>

<details>
<summary><strong>另外 28 个课程衍生与独立项目（按方向分组）</strong></summary>
<br />

#### 学生工具、库与网页应用

| 项目 | 做的是什么 |
| --- | --- |
| [monash-tools-docs](https://github.com/Waldo0926/monash-tools-docs) | Monash 学生工具的中英文 Astro Starlight 安装与使用指南，页面可直接交给 AI 自动安装（[网站](https://docs.secureview.tech/zh-cn/)）。 |
| [ed-web](https://github.com/Waldo0926/ed-web) | 隐私优先的纯前端 Ed Discussion 工具，用于抓取、整理、搜索、总结论坛并一键打包课程资料与正文附件，也是 [Monash Study Kit](https://github.com/Waldo0926/monash-study-kit) 的前身之一。 |
| [monash-abroad-tracker-demo](https://github.com/Waldo0926/monash-abroad-tracker-demo) | 交换项目追踪器的公开演示版，用虚构数据（[在线演示](https://waldo0926.github.io/monash-abroad-tracker-demo/)）。私有正式系统自 2026 年 8 月起每天抓取约 164 个项目并遵守 `robots.txt`，支持字段级变化检测、与冻结的上一轮对比和人工核对的 QS 排名。 |
| [monash-content-pipeline](https://github.com/Waldo0926/monash-content-pipeline) | 官方页面归一化变更检测、带出处的本地大模型摘要、Gotenberg A4 PDF 新生手册构建与 Flux + Pillow 封面生成。 |
| [streamswitch](https://github.com/Waldo0926/streamswitch) | 基于 RxJS 的响应式数据包路由小游戏，使用不可变状态、确定性模拟与可测试事件流实现。 |

#### 软件系统、网络与基础设施

| 项目 | 做的是什么 |
| --- | --- |
| [ops-postmortems](https://github.com/Waldo0926/ops-postmortems) | 实习期间真实 Linux 服务器故障的脱敏复盘：nftables 误拦 IPv6 NDP、路由器重启后现场传感器离线、GPU 视频批处理逐帧核对后回滚，CI 会拦下真实 IP、域名和名字。 |
| [edge-fleet-ops-automation](https://github.com/Waldo0926/edge-fleet-ops-automation) | 早期 Linux 边缘节点集群巡检、磁盘健康与状态化告警工具的脱敏历史重构版。 |
| [enterprise-network-security-architecture](https://github.com/Waldo0926/enterprise-network-security-architecture) | 虚构企业的网络安全设计，写成 architecture-as-code，由 CI 里的校验器自动检查。 |
| [homelab-network-automation](https://github.com/Waldo0926/homelab-network-automation) | 基于爱快路由器 API 的家庭实验室网络自动化历史重构：受控连接清理、WAN/PPPoE/LAN 监控与状态化告警/恢复追踪。 |
| [wifi-site-survey-analysis](https://github.com/Waldo0926/wifi-site-survey-analysis) | 隐私安全的 Wi-Fi 现场勘测分析：RSSI、信道使用、物理 AP 去重漫游分析与可复现 Python 可视化。 |
| [waldo0926.github.io](https://github.com/Waldo0926/waldo0926.github.io) | 中英双语工程博客与公开项目归档，基于 Jekyll、GitHub Pages 与 VPS 自动同步（[网站](https://blog.secureview.tech/zh/)）。 |
| [uptime](https://github.com/Waldo0926/uptime) | 个人公开服务的自动状态监控与在线状态页（[状态页](https://waldo0926.github.io/uptime/)）。 |

#### 算法、数据结构与底层编程

| 项目 | 做的是什么 |
| --- | --- |
| [advanced-string-algorithms](https://github.com/Waldo0926/advanced-string-algorithms) | 纯 Python 高级字符串算法：Ukkonen 后缀树、BWT 近似匹配、Z 算法精确匹配、Rabin-Karp 滚动哈希与 Miller-Rabin 素性测试，附 pytest 测试。 |
| [c-cpp-programming-foundations](https://github.com/Waldo0926/c-cpp-programming-foundations) | 本科阶段的 C/C++ 练习、调试训练和 CCF CSP 题解，从 2021 年的课程材料里整理出来，去掉了可执行文件、IDE 缓存和别人的提交。 |
| [classical-algorithms-cpp](https://github.com/Waldo0926/classical-algorithms-cpp) | C++ 经典算法：动态规划、回溯、分支限界、分治与遗传算法。 |
| [data-structures-labs-cpp](https://github.com/Waldo0926/data-structures-labs-cpp) | 基于早期 C 风格数据结构课程实验重构的现代 C++17 实现，涵盖栈、队列、树、哈夫曼编码、图与排序。 |
| [bst-record-management-cpp](https://github.com/Waldo0926/bst-record-management-cpp) | 由早期数据结构课程设计重构的现代 C++17 二叉搜索树信息管理系统。 |
| [bike-share-visualizer-cpp](https://github.com/Waldo0926/bike-share-visualizer-cpp) | 将 2021 年课程设计中基于 MFC 的共享单车站点可视化程序，重构为带真实数据测试与跨平台 CI 的现代 C++17 实现。 |
| [n-queens-algorithm-visualizer](https://github.com/Waldo0926/n-queens-algorithm-visualizer) | N 皇后算法可视化：回溯、状态空间剪枝与爬山算法对比。 |
| [MARIE-Bitmap-Text-Renderer](https://github.com/Waldo0926/MARIE-Bitmap-Text-Renderer) | MARIE 汇编位图渲染器：间接寻址、指针运算、4×8 字体、内存映射显示与 Python 参考模型。 |

#### 数据、机器学习与分析

| 项目 | 做的是什么 |
| --- | --- |
| [tensorflow-cnn-image-classification](https://github.com/Waldo0926/tensorflow-cnn-image-classification) | 基于 TensorFlow/Keras 的 CIFAR-10 与 MNIST CNN 可复现实验、自动评估与模型结构对比。 |
| [student-performance-ml-pipeline](https://github.com/Waldo0926/student-performance-ml-pipeline) | 基于 scikit-learn 的学生成绩分类：避免数据泄漏，涵盖 SVM、随机森林、超参数调优与类别不平衡评估。 |
| [pattern-recognition-from-scratch](https://github.com/Waldo0926/pattern-recognition-from-scratch) | 使用 NumPy 从零实现经典模式识别算法：朴素贝叶斯、感知机、Fisher LDA、K-Means、FCM 与 HMM。 |
| [animal-expert-system](https://github.com/Waldo0926/animal-expert-system) | 符号 AI：用产生式规则知识库和正向推理引擎，从可观察的特征推断动物种类。 |
| [million-row-tweet-analysis-bash-r](https://github.com/Waldo0926/million-row-tweet-analysis-bash-r) | 使用 Unix/Bash 流式管道、CSV 安全 Python 解析与 R 聚合/可视化分析 147 万条推文。 |

#### 数据库、机器人与信号处理

| 项目 | 做的是什么 |
| --- | --- |
| [database-systems-sql-labs](https://github.com/Waldo0926/database-systems-sql-labs) | 数据库系统课程实验与 T-SQL 实践，涵盖查询、关系设计、视图、索引、触发器与存储过程。 |
| [digital-signal-processing-matlab](https://github.com/Waldo0926/digital-signal-processing-matlab) | MATLAB 数字信号处理实验：FFT、采样、窗函数、FIR/IIR 滤波与生命体征分析。 |
| [puma560-robot-trajectory-planning](https://github.com/Waldo0926/puma560-robot-trajectory-planning) | 基于 MATLAB 的 PUMA 560 机器人运动学、欧拉角变换与笛卡尔轨迹规划仿真。 |

</details>

## 技术方向

`Python` · `TypeScript` · `C++` · `MCP` · `Ollama` · `RAG` · `FastAPI` · `aiohttp` · `Vue` · `Nuxt` · `Astro` · `PostgreSQL` · `MySQL` · `SQLite` · `pytest` · `Playwright` · `Docker` · `Linux` · `Nginx` · `RxJS` · `网络安全` · `基础设施自动化` · `GitHub Actions`

## 作品集说明

有几个仓库是在重做我本科早期的课程项目。遇到这种情况，我会把项目的历史记录保留清楚，把原本的课程作业和后来的重构、测试、文档、工程改进部分区分开。已经收尾的课程作业仓库（共 19 个）已在 GitHub 标为只读归档，方便浏览时一眼区分长期维护的生产项目与历史课程作品集。

另外有一些仓库是从真实私有环境中脱敏重构出来的公开展示版本；会保留工程思路，但不会公开凭据、私有拓扑、运营标识或生产环境细节。

**[查看全部仓库 →](https://github.com/Waldo0926?tab=repositories)**

## 📫 联系方式

<p align="center">
  <a href="mailto:wensx0926@gmail.com"><img src="https://img.shields.io/badge/%E9%82%AE%E7%AE%B1-wensx0926%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="邮箱" /></a>
  <a href="mailto:swen0027@student.monash.edu"><img src="https://img.shields.io/badge/%E5%AD%A6%E6%A0%A1%E9%82%AE%E7%AE%B1-swen0027%40student.monash.edu-006DAE?style=for-the-badge&logo=gmail&logoColor=white" alt="学校邮箱" /></a>
  <a href="https://www.linkedin.com/in/shuoxun-wen/"><img src="https://img.shields.io/badge/LinkedIn-Shuoxun%20Wen-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <br />
  <a href="https://blog.secureview.tech/zh/"><img src="https://img.shields.io/badge/%E5%8D%9A%E5%AE%A2-blog.secureview.tech-222222?style=for-the-badge&logo=jekyll&logoColor=white" alt="博客" /></a>
  <a href="https://docs.secureview.tech/zh-cn/"><img src="https://img.shields.io/badge/%E5%B7%A5%E5%85%B7%E6%8C%87%E5%8D%97-docs.secureview.tech-1e5eff?style=for-the-badge&logo=astro&logoColor=white" alt="工具指南" /></a>
  <a href="https://u.wechat.com/MF78QB01Ooq7L9GHgP8kzJ4?s=4"><img src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1-WenSX0926-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="微信" /></a>
</p>

<table align="center">
  <tr>
    <td align="center" width="220"><img src="./assets/contact/wechat.webp" width="150" alt="微信二维码" /><br /><sub><strong>微信</strong><br /><a href="https://u.wechat.com/MF78QB01Ooq7L9GHgP8kzJ4?s=4">WenSX0926</a></sub></td>
    <td align="center" width="220"><img src="./assets/contact/mamo-official.webp" width="150" alt="马莫百科公众号二维码" /><br /><sub><strong>公众号</strong><br />马莫百科</sub></td>
  </tr>
</table>

## GitHub 活动

<!-- RECENT_ACTIVITY:START -->
### 最近动态

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/activity/activity-zh-dark.svg" />
    <img src="./assets/activity/activity-zh-light.svg" width="480" alt="最近 7 天的提交、PR 和代码增删" />
  </picture>
</p>

- **[waldo0926.github.io](https://github.com/Waldo0926/waldo0926.github.io)** · 中英双语工程博客与公开项目归档（Jekyll）。 <sub>36 次提交 · 27 个 PR</sub>
- **[wechat-bot](https://github.com/Waldo0926/wechat-bot)** · 马莫百科微信与 Monash Hub 问答机器人：规则优先，大模型只摘原文，答不上转人工。 <sub>17 次提交 · 17 个 PR</sub>
- **[monash-hub](https://github.com/Waldo0926/monash-hub)** · 给 Monash 学生用的课程、学位和官方政策检索网站，已上线。 <sub>17 次提交 · 14 个 PR</sub>
- **[monash-tools-docs](https://github.com/Waldo0926/monash-tools-docs)** · Monash 学生工具的中英文 Astro Starlight 安装与使用指南。 <sub>7 次提交 · 7 个 PR</sub>
- **[monash-study-kit](https://github.com/Waldo0926/monash-study-kit)** · 把 Moodle、Ed 与 OnTrack 接到 Claude、ChatGPT、Cursor 或 Hermes 的本地 MCP 服务和命令行工具。 <sub>7 次提交 · 6 个 PR</sub>
- **[SecureView](https://github.com/Waldo0926/SecureView)** · 四人毕业设计，浏览器端加密的文件共享平台。私有团队仓库的提交也算在这里。 <sub>5 次提交 · 5 个 PR</sub>
- 另外 10 个私有仓库

<sub>统计各仓库默认分支上的提交和我开的 PR，包括私有仓库。由 GitHub Actions 每天更新，上次更新 2026-12-15。</sub>
<!-- RECENT_ACTIVITY:END -->

### 3D 贡献日历

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-green.svg" />
  <img src="./profile-3d-contrib/profile-green.svg" width="100%" alt="3D 贡献日历、语言占比和活动雷达图" />
</picture>

<sub>由 GitHub Actions 每天用 <a href="https://github.com/yoshi389111/github-profile-3d-contrib">github-profile-3d-contrib</a> 自动生成。</sub>
