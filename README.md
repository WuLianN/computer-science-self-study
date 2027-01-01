# 🎓 自考本科 · 计算机科学与技术 学习笔记

个人自学考试（专升本）备考资料仓库：纯静态 HTML/CSS/SVG/JavaScript，无构建、免登录，已托管 GitHub Pages，在线浏览：<https://wuliann.github.io/computer-science-self-study/>

| 入口 | 说明 |
| --- | --- |
| [首页 index.html](https://wuliann.github.io/computer-science-self-study/index.html) | 站点首页：科目导航、最近阅读、上机练习入口 |
| [考试进度.html](https://wuliann.github.io/computer-science-self-study/考试进度.html) | 21 门课程进度看板（已通过 7 门 · 下站 2027.1） |
| [冲刺计划-2027年1月.html](https://wuliann.github.io/computer-science-self-study/冲刺计划-2027年1月.html) | 2027 年 1 月 9–10 日四门冲刺的逐日安排 |
| [AGENTS.md](AGENTS.md) | 维护约定：新建/修改页面前先读 |

> ⚠️ 本仓库内容仅供个人学习交流参考，真题版权归原命题机构所有。

---

## 📂 仓库结构

```
.
├── index.html                 # 站点首页（科目导航）
├── 考试进度.html               # 考试科目进度看板（21 门课程进度）
├── 冲刺计划-2027年1月.html      # 2027.1 考前 7 天冲刺计划
├── programming-practice/      # C / Python 上机练习导航
├── assets/                    # theme.css（共享设计系统）· dock.js（停靠胶囊/hero折叠）· reading.js（阅读记录）
└── <课程目录>/                 # 命名：英文名-五位课程代码
```

| 课程（代码） | 目录 | 现有资料 |
| --- | --- | --- |
| 离散数学 02324 | `discrete-mathematics-02324/` | 知识点 · 3 套真题 · 考前抢分 |
| 高等数学（工本）00023 | `advanced-mathematics-00023/` | 知识点 · 2 套真题 · 考前抢分 |
| 高级语言程序设计 13013（C） | `high-level-programming-13013/` | 知识点 · 2 套真题 · 考前抢分 |
| 计算机高级程序设计 08074（Python） | `advanced-computer-programming-08074/` | 考纲 · 知识点 · 2 套真题 · 考前抢分 |
| 信息与网络安全管理 03344 | `information-network-security-management-03344/` | 考纲 · 知识点 · 2 套真题 · 考前抢分 |
| 数据库原理与技术 13009 | `database-principles-applications-13009/` | 考纲 · 知识点 · 1 套真题 · 考前抢分 |
| 人工智能与大数据 13011 | `ai-big-data-13011/` | 考纲 · 知识点 · 1 套真题 · 考前抢分 · 技术前沿 |
| 高级语言程序设计实践 13014 | `high-level-programming-practice-13014/` | 大纲 · 题型示例 · 示例代码 · 版本原文 |
| 计算机高级程序设计实践 08075 | `advanced-computer-programming-practice-08075/` | 同上 |
| 数据结构与算法实践 13004 | `data-structures-algorithms-practice-13004/` | 同上 |
| 软件工程实践 13006 | `software-engineering-practice-13006/` | 同上（含 5 张 SVG 图） |
| 信息与网络安全管理实践 03345 | `information-network-security-management-practice-03345/` | 同上 |

- 笔试课通常是 `考纲.html` + `知识点/` + `真题/` + `考前抢分.html`；实践课是 `index.html` + `题型示例.html` + `示例代码/` + `版本/`。各课程的具体收录说明、教材与易错点见其目录下的 `README.md`。
- 文件清单以各目录导航页和实际文件为准；新增课程的流程见 [AGENTS.md](AGENTS.md)。

---

## 🧪 实践资料与时效维护（摘要）

- 笔试 / 实践分开建目录：C 笔试 **13013** / 实践 **13014**，Python 笔试 **08074** / 实践 **08075**，信息安全笔试 **03344** / 实践 **03345**；另收数据结构实践 **13004**、软件工程实践 **13006**。
- 固定课程入口为课程目录的 `index.html`；大纲按 `版本/YYYY-MM-DD/` 归档并保留旧版与原文 PDF，日期取华工官网标注的发布日期（现五份均为 2026-01-16，2026-11-26 核对）。发布日期、官网核对日期、适用考期分别记录，不自动判废。
- 报名、考核安排以学校当期通知为准，本站不自动监测更新，报考前请人工核对；来源见[华工计算机专业实践大纲目录](https://sce.scut.edu.cn/zkpx/jsjkxyjs/list.htm)。原文与本站归纳分开，示例标注"本站自编、非官方答案"。

详细规则（版本目录、通知归档、示例代码与验证环境等）见 [AGENTS.md](AGENTS.md)。

---

## ✅ 考试科目进度

共 **21** 门（笔试 15 · 实践/论文 6）：已通过 **7** 门（笔试 7/15、实践 0/6，已修学分 29），待考 14 门；2027 年 1 月报考 03344、08074、13009、13011。

进度数据与可视化都在 [考试进度.html](https://wuliann.github.io/computer-science-self-study/考试进度.html) 维护：改页内 `COURSES` 数组的 `passed` 即可（`term` 考期、`credit` 学分）；页面只展示过关状态，**不记录分数**。不要因新增目录自动勾选。

---

## 📄 许可协议

本项目以 [MIT License](LICENSE) 开源。
