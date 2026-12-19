# Hi, I'm Shuoxun Wen 👋

**English** · [中文](https://github.com/Waldo0926/Waldo0926/blob/main/README.zh-CN.md)

<p align="center">
  <a href="https://www.monash.edu.my/"><img src="https://img.shields.io/badge/Monash%20University-Computer%20Science-7c3aed?style=for-the-badge" alt="Monash University - Computer Science" /></a>
  <a href="https://www.monash.edu.my/study/why/our-world-university-rankings"><img src="https://img.shields.io/badge/QS%20World%20Ranking-31st%20%282027%29-eab308?style=for-the-badge" alt="QS World Ranking - 31st (2027)" /></a>
  <a href="https://github.com/Waldo0926"><img src="https://img.shields.io/badge/Location-Malaysia%20%2F%20China-2563eb?style=for-the-badge" alt="Location - Malaysia / China" /></a>
</p>

I study **Computer Science (Algorithms & Software) at Monash University Malaysia**. My recent work focuses on trustworthy LLM question answering: verbatim grounded answers, abstention, human-reviewed knowledge updates, and LLM evaluation reliability. I also build student tools, backend services, and self-hosted Linux systems. Open to RA and research collaboration.

I write about the engineering decisions and the things that went wrong on my **[blog](https://sxwen.com)**. The **[project archive](https://sxwen.com/projects/)** has a shorter description of each public repository.

## Selected Projects

<p align="center">
  <a href="https://github.com/Waldo0926/wechat-bot"><img src="./assets/profile-cards/en/mumguide-wechat-bot.svg?v=3" width="47%" alt="MUMGuide Q&A Bot" /></a>
  <a href="https://github.com/Waldo0926/quotegate"><img src="./assets/profile-cards/en/quotegate.svg?v=1" width="47%" alt="quotegate" /></a>
  <br /><br />
  <a href="https://github.com/Waldo0926/monash-hub"><img src="./assets/profile-cards/en/monash-hub.svg?v=5" width="47%" alt="Monash Hub" /></a>
  <a href="https://github.com/Waldo0926/monash-study-kit"><img src="./assets/profile-cards/en/monash-study-kit.svg?v=7" width="47%" alt="Monash Study Kit" /></a>
  <br /><br />
  <a href="https://github.com/Waldo0926/isolated-local-ai-gateway"><img src="./assets/profile-cards/en/isolated-local-ai-gateway.svg?v=3" width="47%" alt="Isolated Local AI Gateway" /></a>
  <a href="https://github.com/Waldo0926/personal-infra-dr-suite"><img src="./assets/profile-cards/en/personal-infra-dr-suite.svg?v=2" width="47%" alt="Personal Infra DR Suite" /></a>
  <br /><br />
  <a href="https://github.com/Waldo0926/SecureView"><img src="./assets/profile-cards/en/secureview.svg?v=4" width="47%" alt="SecureView" /></a>
  <a href="https://github.com/Waldo0926/monash-attendance-reminder"><img src="./assets/profile-cards/en/attendance-helper.svg?v=2" width="47%" alt="Monash Attendance Helper" /></a>
</p>

<details>
<summary><strong>Project details, live links &amp; packages</strong></summary>
<br />

- **[MUMGuide Q&A Bot](https://github.com/Waldo0926/wechat-bot)**: Chinese Q&A for 马莫百科 on WeChat, the official account and Monash Hub, with speculative retrieval, remote GPU reranking, source links and a quote-checking fallback (1,177-question evaluation: 83% answerable accuracy, 87% unanswerable abstention).
- **[quotegate](https://github.com/Waldo0926/quotegate)**: zero-dependency Python library on [PyPI](https://pypi.org/project/quotegate/) extracted from MUMGuide Q&A Bot: enforces verbatim quote-only LLM responses verified against source passages in code.
- **[Monash Hub](https://monashhub.secureview.tech)**: look up Monash units, plan a degree, calculate WAM/GPA, check key dates and Malaysia tuition fees, and read official guides with the source next to each answer ([code](https://github.com/Waldo0926/monash-hub)).
- **[Monash Study Kit](https://github.com/Waldo0926/monash-study-kit)**: published on [PyPI](https://pypi.org/project/monash-study-kit/): your AI app reads your own Moodle, Ed and OnTrack/Doubtfire, with full-text search, budgeted unit context packs (`<untrusted_content>` boundaries), whole-unit exports, `monash connect hermes` and `monash semester` `.ics` views. Local library auth (`1.23`), school mail, attendance and OnTrack writes are optional and confirm before anything is written ([guide](https://docs.sxwen.com/study-kit/)).
- **[Isolated Local AI Gateway](https://github.com/Waldo0926/isolated-local-ai-gateway)**: user-level Ollama isolation, 11-model 20 GB VRAM benchmark, lazy-loaded `bge-m3`/reranker GPU server with idle unload, and a `nologin` reverse SSH tunnel.
- **[Personal Infra DR Suite](https://github.com/Waldo0926/personal-infra-dr-suite)**: pull-based 3-2-1 off-site PostgreSQL and online SQLite backups, gzip/integrity checks, Uptime Kuma, Immich and GitHub cold-mirror templates.
- **[SecureView](https://github.com/Waldo0926/SecureView)**: encrypted file sharing, integrity verification, deterministic security agent and audit trails, built with our four-person FYP team ([website](https://secureview.tech), [team repo](https://github.com/jsonrar/fyp-secure-file-platform)).
- **[Monash Attendance Helper](https://github.com/Waldo0926/monash-attendance-reminder)**: Chrome extension that finds attendance codes via local OCR; the student confirms any submission. On the [Chrome Web Store](https://chromewebstore.google.com/detail/monash-attendance-helper/mnbkcmgkjmfngcifndchaidndhdfafcd).

</details>

**[Read the blog](https://sxwen.com)** · **[Browse the full project archive](https://sxwen.com/projects/)** · **[Tool guides](https://docs.sxwen.com)** · **[Monash Study Kit on PyPI](https://pypi.org/project/monash-study-kit/)** · **[quotegate on PyPI](https://pypi.org/project/quotegate/)** · **[Service status](https://waldo0926.github.io/uptime/)**

## More Projects

### Project Landscape

<p align="center">
  <img src="./assets/profile-overview/project-landscape-en.svg?v=11" width="100%" alt="Project landscape overview" />
</p>

<details>
<summary><strong>28 more coursework-derived and independent projects, grouped by area</strong></summary>
<br />

#### Student Tools, Libraries & Web Utilities

| Project | What it does |
| --- | --- |
| [monash-tools-docs](https://github.com/Waldo0926/monash-tools-docs) | Bilingual Astro Starlight install and usage guides for the Monash student tools, written so a student can hand the page to their AI ([live site](https://docs.sxwen.com)). |
| [ed-web](https://github.com/Waldo0926/ed-web) | A privacy-first, client-side web app for fetching, organising, searching, summarising and one-click zipping Ed Discussion lessons and attachments, before [Monash Study Kit](https://github.com/Waldo0926/monash-study-kit). |
| [monash-abroad-tracker-demo](https://github.com/Waldo0926/monash-abroad-tracker-demo) | Public demo of my exchange tracker on synthetic data ([live demo](https://waldo0926.github.io/monash-abroad-tracker-demo/)). The private system has crawled ~164 programs daily since August 2026, honouring `robots.txt`, with field-level change detection, a frozen previous-round comparison and hand-verified QS rankings. |
| [monash-content-pipeline](https://github.com/Waldo0926/monash-content-pipeline) | Whitespace-normalized official-page diffing, source-grounded local LLM briefs, Gotenberg A4 PDF handbook compilation and Flux + Pillow cover generation. |
| [streamswitch](https://github.com/Waldo0926/streamswitch) | An RxJS packet-routing game demonstrating immutable state, typed event streams, deterministic simulation, and testable functional-reactive architecture. |

#### Software Systems, Networking & Infrastructure

| Project | What it does |
| --- | --- |
| [ops-postmortems](https://github.com/Waldo0926/ops-postmortems) | Sanitized write ups of real Linux server incidents from my internship: nftables blocking IPv6 NDP, site sensors lost after a router reboot, and a GPU video batch rolled back after frame checks. A CI check blocks real IPs, domains and names. |
| [edge-fleet-ops-automation](https://github.com/Waldo0926/edge-fleet-ops-automation) | Sanitized historical reconstruction of Linux fleet health checks, disk/workload audits and stateful alerts. |
| [enterprise-network-security-architecture](https://github.com/Waldo0926/enterprise-network-security-architecture) | Fictional enterprise network design written as architecture-as-code and checked by an automated validator in CI. |
| [homelab-network-automation](https://github.com/Waldo0926/homelab-network-automation) | A sanitized historical reconstruction of iKuai homelab automation with router API integration, guarded connection cleanup, WAN/PPPoE/LAN monitoring, and stateful alert/recovery tracking. |
| [wifi-site-survey-analysis](https://github.com/Waldo0926/wifi-site-survey-analysis) | Privacy-safe Wi-Fi site survey analysis with RSSI, channel usage, and physical-AP-aware roaming overlap. |
| [waldo0926.github.io](https://github.com/Waldo0926/waldo0926.github.io) | Bilingual engineering blog and public project archive built with Jekyll and served on Cloudflare Pages ([live site](https://sxwen.com)). |
| [uptime](https://github.com/Waldo0926/uptime) | Automated uptime monitor and status page for my public services ([status page](https://waldo0926.github.io/uptime/)). |

#### Algorithms, Data Structures & Low-Level Programming

| Project | What it does |
| --- | --- |
| [advanced-string-algorithms](https://github.com/Waldo0926/advanced-string-algorithms) | Pure-Python Ukkonen suffix trees, BWT approximate matching, Z-based exact matching, Rabin-Karp rolling hashes and Miller-Rabin primality testing, with pytest. |
| [c-cpp-programming-foundations](https://github.com/Waldo0926/c-cpp-programming-foundations) | Undergraduate C/C++ exercises, debugging practice and CCF CSP solutions, rebuilt from 2021 coursework with binaries, IDE caches and other people's submissions left out. |
| [classical-algorithms-cpp](https://github.com/Waldo0926/classical-algorithms-cpp) | Classic algorithms in C++: dynamic programming, backtracking, branch and bound, divide and conquer, and genetic algorithms. |
| [data-structures-labs-cpp](https://github.com/Waldo0926/data-structures-labs-cpp) | Modernised C++17 implementations covering stacks, queues, trees, Huffman coding, graphs and sorting. |
| [bst-record-management-cpp](https://github.com/Waldo0926/bst-record-management-cpp) | Modernised C++17 BST record management system with CRUD, persistence, RAII, tests and CI. |
| [bike-share-visualizer-cpp](https://github.com/Waldo0926/bike-share-visualizer-cpp) | A modernised C++17 reimplementation of an MFC bike-share station visualiser, with real-data tests and cross-platform CI. |
| [n-queens-algorithm-visualizer](https://github.com/Waldo0926/n-queens-algorithm-visualizer) | N-Queens algorithm visualizer with backtracking, state-space pruning, and hill climbing. |
| [MARIE-Bitmap-Text-Renderer](https://github.com/Waldo0926/MARIE-Bitmap-Text-Renderer) | MARIE assembly bitmap renderer with indirect addressing, pointer arithmetic, a 4×8 font, and a memory-mapped framebuffer. |

#### Data, ML & Analytics

| Project | What it does |
| --- | --- |
| [tensorflow-cnn-image-classification](https://github.com/Waldo0926/tensorflow-cnn-image-classification) | Reproducible TensorFlow/Keras CNN experiments on CIFAR-10 and MNIST with automated evaluation. |
| [student-performance-ml-pipeline](https://github.com/Waldo0926/student-performance-ml-pipeline) | Leakage-safe student grade classification with scikit-learn pipelines, SVM, Random Forest, and imbalance-aware evaluation. |
| [pattern-recognition-from-scratch](https://github.com/Waldo0926/pattern-recognition-from-scratch) | Classical pattern-recognition algorithms implemented from scratch with NumPy: Naive Bayes, Perceptron, Fisher LDA, K-Means, FCM, HMM. |
| [animal-expert-system](https://github.com/Waldo0926/animal-expert-system) | Symbolic AI: identifies animals from observable features with a production-rule knowledge base and a forward-chaining inference engine. |
| [million-row-tweet-analysis-bash-r](https://github.com/Waldo0926/million-row-tweet-analysis-bash-r) | Streaming analysis of 1.47M tweets using Unix/Bash pipelines, CSV-safe Python parsing, and R aggregation/visualisation. |

#### Databases, Robotics & Signal Processing

| Project | What it does |
| --- | --- |
| [database-systems-sql-labs](https://github.com/Waldo0926/database-systems-sql-labs) | Database systems labs covering SQL queries, relational design, views, indexes, triggers, stored procedures and cursors. |
| [digital-signal-processing-matlab](https://github.com/Waldo0926/digital-signal-processing-matlab) | MATLAB DSP experiments: FFT, sampling, windowing, FIR/IIR filtering and vital-sign analysis. |
| [puma560-robot-trajectory-planning](https://github.com/Waldo0926/puma560-robot-trajectory-planning) | MATLAB simulation of PUMA 560 robot kinematics, Euler-angle transformations and Cartesian trajectory planning. |

</details>

## Technical Focus

`Python` · `TypeScript` · `C++` · `MCP` · `Ollama` · `RAG` · `LLM Evaluation` · `FastAPI` · `aiohttp` · `Vue` · `Nuxt` · `Astro` · `PostgreSQL` · `MySQL` · `SQLite` · `pytest` · `Playwright` · `Docker` · `Linux` · `Nginx` · `RxJS` · `Network Security` · `Infrastructure Automation` · `GitHub Actions`

## Portfolio Notes

Some repositories revisit coursework from my earlier undergraduate studies. Where that is the case, I keep the project history explicit and separate the original coursework from later refactoring, testing, documentation, and engineering improvements. Completed coursework repositories (19 repos) are archived read-only on GitHub so active production systems and libraries stand out clearly.

Other repositories are sanitized reconstructions of systems that previously ran in private environments. Those projects preserve the engineering approach while intentionally removing credentials, private topology, operational identifiers, and production-specific details.

**[View all repositories →](https://github.com/Waldo0926?tab=repositories)**

## 📫 Get in touch

<p align="center">
  <a href="mailto:wensx0926@gmail.com"><img src="https://img.shields.io/badge/Email-wensx0926%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="mailto:swen0027@student.monash.edu"><img src="https://img.shields.io/badge/Monash-swen0027%40student.monash.edu-006DAE?style=for-the-badge&logo=gmail&logoColor=white" alt="Monash email" /></a>
  <a href="https://www.linkedin.com/in/shuoxun-wen/"><img src="https://img.shields.io/badge/LinkedIn-Shuoxun%20Wen-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <br />
  <a href="https://sxwen.com/"><img src="https://img.shields.io/badge/Blog-sxwen.com-222222?style=for-the-badge&logo=jekyll&logoColor=white" alt="Blog" /></a>
  <a href="https://docs.sxwen.com/"><img src="https://img.shields.io/badge/Docs-docs.sxwen.com-1e5eff?style=for-the-badge&logo=astro&logoColor=white" alt="Tool guides" /></a>
  <a href="https://u.wechat.com/MF78QB01Ooq7L9GHgP8kzJ4?s=4"><img src="https://img.shields.io/badge/WeChat-WenSX0926-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat" /></a>
</p>

<table align="center">
  <tr>
    <td align="center" width="220"><img src="./assets/contact/wechat.webp" width="150" alt="WeChat QR code" /><br /><sub><strong>WeChat</strong><br /><a href="https://u.wechat.com/MF78QB01Ooq7L9GHgP8kzJ4?s=4">WenSX0926</a></sub></td>
    <td align="center" width="220"><img src="./assets/contact/mamo-official.webp" width="150" alt="马莫百科 WeChat channel QR code" /><br /><sub><strong>马莫百科</strong><br />my WeChat channel</sub></td>
  </tr>
</table>

## GitHub Activity

<!-- RECENT_ACTIVITY:START -->
### Recent Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/activity/activity-en-dark.svg" />
    <img src="./assets/activity/activity-en-light.svg" width="480" alt="Commits, pull requests and lines changed in the last 7 days" />
  </picture>
</p>

- **[waldo0926.github.io](https://github.com/Waldo0926/waldo0926.github.io)** · Bilingual engineering blog and public project archive built with Jekyll. <sub>40 commits · 31 PRs</sub>
- **[wechat-bot](https://github.com/Waldo0926/wechat-bot)** · WeChat and Monash Hub Q&A bot: rules first, quote-only AI fallback, the rest to a human. <sub>29 commits · 26 PRs</sub>
- **[monash-hub](https://github.com/Waldo0926/monash-hub)** · Independent Monash student platform for course search, official information retrieval, study planning, WAM/GPA tools and community features. <sub>25 commits · 21 PRs</sub>
- **[monash-study-kit](https://github.com/Waldo0926/monash-study-kit)** · Local MCP server and CLI connecting Moodle, Ed and OnTrack to Claude, ChatGPT, Codex, Cursor or Hermes. <sub>9 commits · 8 PRs</sub>
- **[monash-tools-docs](https://github.com/Waldo0926/monash-tools-docs)** · Bilingual Astro Starlight install and usage guides for Monash student tools. <sub>7 commits · 7 PRs</sub>
- **[SecureView](https://github.com/Waldo0926/SecureView)** · Four-person Final Year Project: encrypted file sharing in the browser. Commits to the private team repo are counted here. <sub>5 commits · 5 PRs</sub>
- 11 other private repos

<sub>Commits on each repo's default branch and PRs I opened, private repos included. Updated daily by a GitHub Actions workflow, last run 2026-12-18.</sub>
<!-- RECENT_ACTIVITY:END -->

### 3D Contribution Graph

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-green.svg" />
  <img src="./profile-3d-contrib/profile-green.svg" width="100%" alt="3D contribution calendar, language breakdown and activity radar" />
</picture>

<sub>Updated daily by a GitHub Actions workflow using <a href="https://github.com/yoshi389111/github-profile-3d-contrib">github-profile-3d-contrib</a>.</sub>
