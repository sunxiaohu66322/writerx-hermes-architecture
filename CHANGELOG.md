# 版本变更记录（CHANGELOG）

> 本仓库由 `github-project-push` 版本化同步维护。**每次同步 = 远端历史之上的一个新 commit + 一个 tag**。
> 第三方 AI / 协作者：从最新一条往下读，就能看到这套系统每一次改了什么、为什么改、改动落在哪些文件。
> 看某一版完整差异：`git show <tag>`，或 GitHub 的 `/commits/<tag>` 页。
> 「基线 commit」= 这一版的上一版提交；本版 SHA 用 `git rev-parse <tag>` 取（提交自身不能写自己的 SHA）。
> 本文件与 `VERSIONS.md` 自身的更新不重复计入下面的改动清单。
> 注：`raw.githubusercontent.com` 有 CDN 缓存，刚推完的几分钟内可能读到上一版；
> 想确认最新版，请看仓库根本文件的**网页渲染**或 `/tags` 页（实时），或 `git show <tag>`。

## v8 · 2026-11-29 00:54:23 +08:00 · 根文档彻底去掉固定版本号：README 与自包含包顶部改为「每次同步重写、不写死版本」，版本判断只留 VERSIONS 首行与 /tags 两个实时入口

- 标签：`v8` ｜ 基线 commit（上一版）：`fd62d23bf` ｜ 密钥终检：**0 命中** ｜ 纳入 **69** 文件 / 排除 **0**
- 本版有意义的改动 **2** 项（A 新增 / M 修改 / D 删除 / R 改名）：
  - `M` `README.md`
  - `M` `WriterX-Hermes-自包含包.md`
- 本版提交 SHA：`git rev-parse v8`；改动记录同步维护在 `VERSIONS.md` 与仓库 tags 页。

## v7 · 2026-11-29 00:52:29 +08:00 · 根文档版本号去硬编码：README/自包含包顶部「当前 v2」改为「以 VERSIONS.md 首行与 /tags 为准」，四份根文档的 v2 计数改为时点标注，消除外部 AI 误判版本

- 标签：`v7` ｜ 基线 commit（上一版）：`298cfabd2` ｜ 密钥终检：**0 命中** ｜ 纳入 **69** 文件 / 排除 **0**
- 本版有意义的改动 **4** 项（A 新增 / M 修改 / D 删除 / R 改名）：
  - `M` `00_读我_AI-FIRST.md`
  - `M` `README.md`
  - `M` `WriterX-Hermes-自包含包.md`
  - `M` `llms.txt`
- 本版提交 SHA：`git rev-parse v7`；改动记录同步维护在 `VERSIONS.md` 与仓库 tags 页。

## v6 · 2026-11-29 00:21:57 +08:00 · 安装地址变更：WriterX Hermes 迁至 H:\WriterXHermes\WriterX Hermes.exe，仓库内路径文档全部同步（旧 H:\新建文件夹 已废弃）

- 标签：`v6` ｜ 基线 commit（上一版）：`968cf0370` ｜ 密钥终检：**0 命中** ｜ 纳入 **69** 文件 / 排除 **0**
- 本版有意义的改动 **75** 项（A 新增 / M 修改 / D 删除 / R 改名）：
  - `R100` `.gitignore`
  - `M` `00_读我_AI-FIRST.md`
  - `M` `03_怎么改.md`
  - `R100` `03_数据库结构.md`
  - `R100` `04_接口清单.md`
  - `R100` `05_文件清单.md`
  - `R100` `06_核心文件导航.md`
  - `D` `9/00_读我_AI-FIRST.md`
  - `D` `9/01_架构.md`
  - `D` `9/02_现状与边界.md`
  - `D` `9/_GITHUB_REPORT.json`
  - `M` `README.md`
  - `M` `WriterX-Hermes-自包含包.md`
  - `R092` `_MANIFEST.json`
  - `R095` `docs/00-团队共用底稿.md`
  - `R100` `docs/00-审计最终报告.md`
  - `R100` `docs/B-数据库结构图.md`
  - `R100` `docs/B-表结构字段说明.md`
  - `R100` `docs/P1-框架差异与付费墙地图.md`
  - `R097` `docs/P2-B2-用户预设行片段.md`
  - `R099` `docs/P2-能力补齐落地.md`
  - `R099` `docs/P3-界面可见性与调用清单.md`
  - `R100` `docs/P4-独立QA结果与残留缺口.md`
  - `R100` `docs/V1-真实界面最终验收.md`
  - `R100` `docs/V2-更新说明-20261113.md`
  - `R100` `docs/V3-更新说明-20261113.md`
  - `R100` `docs/V4-更新说明-20261114.md`
  - `R100` `docs/WhiteX-长会话两插件-改哪里.md`
  - `R097` `docs/交接-界面改造需求.md`
  - `R100` `docs/写作Skill审计.md`
  - `R096` `docs/图片资料包-包A交付.md`
  - `R098` `docs/图片资料包-包B交付.md`
  - `R098` `docs/图片资料包-包C交付.md`
  - `R094` `docs/图片资料包-改造契约.md`
  - `R098` `docs/图片资料包-集成核对.md`
  - `R099` `docs/插件可移植性体检-20261113.md`
  - `R100` `docs/插件市场调研-20261113.md`
  - `R100` `docs/插件接口摘要.md`
  - `R100` `docs/整体协同调用链.md`
  - `R100` `docs/用户操作指南.md`
  - `R100` `docs/系统模块清单与边界.md`
  - `R100` `docs/记忆系统审计.md`
  - `R100` `docs/问题与缺口清单.md`
  - `R100` `src/A_引导器壳/launch.mjs`
  - `R100` `src/A_引导器壳/main.mjs`
  - `R100` `src/A_引导器壳/package.json`
  - `R100` `src/A_引导器壳/state-file.mjs`
  - `R100` `src/A_引导器壳/verify.mjs`
  - `R100` `src/B_产品壳/hub-membership.mjs`
  - `R100` `src/B_产品壳/hub-profile-patch.mjs`
  - `R100` `src/B_产品壳/main.js`
  - `R100` `src/B_产品壳/runtime-env.mjs`
  - `R100` `src/D_技能Skills/SKILL-axu-novel.md`
  - `R100` `src/D_技能Skills/SKILL-inkos-novel-system.md`
  - `R100` `src/D_技能Skills/SKILL-linkos-novel.md`
  - `R100` `src/D_技能Skills/SKILL-novel-studio.md`
  - `R100` `src/D_插件/armor-llm.armor-core.mjs`
  - `R100` `src/D_插件/armor-llm.armor.md`
  - `R100` `src/D_插件/armor-llm.lib.index.js`
  - `R100` `src/D_插件/armor-llm.package.json`
  - …另有 15 项，见 `git show v6 --stat`
- 本版提交 SHA：`git rev-parse v6`；改动记录同步维护在 `VERSIONS.md` 与仓库 tags 页。

## v5 · 2026-11-28 23:56:38 +08:00 · 本地服务控制中心一键上传 · 2026-11-28 23:56:16

- 标签：`v5` ｜ 基线 commit（上一版）：`9e954623d` ｜ 密钥终检：**0 命中** ｜ 纳入 **69** 文件 / 排除 **0**
- 本版有意义的改动 **73** 项（A 新增 / M 修改 / D 删除 / R 改名）：
  - `R100` `9/.gitignore`
  - `A` `9/00_读我_AI-FIRST.md`
  - `A` `9/01_架构.md`
  - `A` `9/02_现状与边界.md`
  - `R100` `9/03_数据库结构.md`
  - `R100` `9/04_接口清单.md`
  - `R100` `9/05_文件清单.md`
  - `R100` `9/06_核心文件导航.md`
  - `R095` `9/README-GITHUB.md`
  - `R075` `9/_GITHUB_MANIFEST.json`
  - `A` `9/_GITHUB_REPORT.json`
  - `R100` `9/_MANIFEST.json`
  - `R100` `9/docs/00-团队共用底稿.md`
  - `R100` `9/docs/00-审计最终报告.md`
  - `R100` `9/docs/B-数据库结构图.md`
  - `R100` `9/docs/B-表结构字段说明.md`
  - `R100` `9/docs/P1-框架差异与付费墙地图.md`
  - `R100` `9/docs/P2-B2-用户预设行片段.md`
  - `R100` `9/docs/P2-能力补齐落地.md`
  - `R100` `9/docs/P3-界面可见性与调用清单.md`
  - `R100` `9/docs/P4-独立QA结果与残留缺口.md`
  - `R100` `9/docs/V1-真实界面最终验收.md`
  - `R100` `9/docs/V2-更新说明-20261113.md`
  - `R100` `9/docs/V3-更新说明-20261113.md`
  - `R100` `9/docs/V4-更新说明-20261114.md`
  - `R100` `9/docs/WhiteX-长会话两插件-改哪里.md`
  - `R100` `9/docs/交接-界面改造需求.md`
  - `R100` `9/docs/写作Skill审计.md`
  - `R100` `9/docs/图片资料包-包A交付.md`
  - `R100` `9/docs/图片资料包-包B交付.md`
  - `R100` `9/docs/图片资料包-包C交付.md`
  - `R100` `9/docs/图片资料包-改造契约.md`
  - `R100` `9/docs/图片资料包-集成核对.md`
  - `R100` `9/docs/插件可移植性体检-20261113.md`
  - `R100` `9/docs/插件市场调研-20261113.md`
  - `R100` `9/docs/插件接口摘要.md`
  - `R100` `9/docs/整体协同调用链.md`
  - `R100` `9/docs/用户操作指南.md`
  - `R100` `9/docs/系统模块清单与边界.md`
  - `R100` `9/docs/记忆系统审计.md`
  - `R100` `9/docs/问题与缺口清单.md`
  - `R100` `9/src/A_引导器壳/launch.mjs`
  - `R100` `9/src/A_引导器壳/main.mjs`
  - `R100` `9/src/A_引导器壳/package.json`
  - `R100` `9/src/A_引导器壳/state-file.mjs`
  - `R100` `9/src/A_引导器壳/verify.mjs`
  - `R100` `9/src/B_产品壳/hub-membership.mjs`
  - `R100` `9/src/B_产品壳/hub-profile-patch.mjs`
  - `R100` `9/src/B_产品壳/main.js`
  - `R100` `9/src/B_产品壳/runtime-env.mjs`
  - `R100` `9/src/D_技能Skills/SKILL-axu-novel.md`
  - `R100` `9/src/D_技能Skills/SKILL-inkos-novel-system.md`
  - `R100` `9/src/D_技能Skills/SKILL-linkos-novel.md`
  - `R100` `9/src/D_技能Skills/SKILL-novel-studio.md`
  - `R100` `9/src/D_插件/armor-llm.armor-core.mjs`
  - `R100` `9/src/D_插件/armor-llm.armor.md`
  - `R100` `9/src/D_插件/armor-llm.lib.index.js`
  - `R100` `9/src/D_插件/armor-llm.package.json`
  - `R100` `9/src/D_插件/armor-llm.proxy.mjs`
  - `R100` `9/src/D_插件/dsh-inkos-bridge.index.js`
  - …另有 13 项，见 `git show v5 --stat`
- 本版提交 SHA：`git rev-parse v5`；改动记录同步维护在 `VERSIONS.md` 与仓库 tags 页。

## v4 · 2026-11-14 03:50:19 +08:00 · v4：AI配图→本地图片资料包三包改造（面板/后端/轮播）+4条本地路由+frames三方同构；node --check全0、书稿6/6哈希不变；真机未验

- 标签：`v4` ｜ 基线 commit（上一版）：`a7afee28b` ｜ 密钥终检：**0 命中** ｜ 纳入 **69** 文件 / 排除 **0**
- 本版有意义的改动 **7** 项（A 新增 / M 修改 / D 删除 / R 改名）：
  - `A` `docs/V4-更新说明-20261114.md`
  - `A` `docs/图片资料包-包A交付.md`
  - `A` `docs/图片资料包-包B交付.md`
  - `A` `docs/图片资料包-包C交付.md`
  - `A` `docs/图片资料包-改造契约.md`
  - `A` `docs/图片资料包-集成核对.md`
  - `M` `llms.txt`
- 本版提交 SHA：`git rev-parse v4`；改动记录同步维护在 `VERSIONS.md` 与仓库 tags 页。

## v3 · 2026-11-13 22:57:30 +08:00 · v3：界面四块改造（18步阶段条/候选采用闸门/工序台进度灯/取证按问题取）+ 长会话两件套移植（graph-memory + dsh-session-shift，独立记忆库）+ 插件市场调研31条/50插件体检/两插件改哪里备忘/需求单原文；4文件node --check rc=0、书稿6/6哈希不变、取证第6章25

- 标签：`v3` ｜ 基线 commit（上一版）：`9f73b3215` ｜ 密钥终检：**0 命中** ｜ 纳入 **63** 文件 / 排除 **0**
- 本版有意义的改动 **6** 项（A 新增 / M 修改 / D 删除 / R 改名）：
  - `A` `docs/V3-更新说明-20261113.md`
  - `A` `docs/WhiteX-长会话两插件-改哪里.md`
  - `A` `docs/交接-界面改造需求.md`
  - `A` `docs/插件可移植性体检-20261113.md`
  - `A` `docs/插件市场调研-20261113.md`
  - `M` `llms.txt`
- 本版提交 SHA：`git rev-parse v3`；改动记录同步维护在 `VERSIONS.md` 与仓库 tags 页。

## v2 · 2026-11-13 00:14:10 +08:00 · v2 刷新：D层 cordis.patch.yml 670行/63id 脱敏重建、@local 插件3→6 补10个关键源码、新增V2更新说明与运行态目录登记；A/B 签名件未改；密钥/排除/串台终检0命中

- 标签：`v2` ｜ 基线 commit（上一版）：`938d47742` ｜ 密钥终检：**0 命中** ｜ 纳入 **58** 文件 / 排除 **0**
- 本版有意义的改动 **23** 项（A 新增 / M 修改 / D 删除 / R 改名）：
  - `M` `00_读我_AI-FIRST.md`
  - `M` `01_架构.md`
  - `M` `02_现状与边界.md`
  - `M` `03_怎么改.md`
  - `M` `05_文件清单.md`
  - `M` `06_核心文件导航.md`
  - `M` `README.md`
  - `M` `WriterX-Hermes-自包含包.md`
  - `M` `_MANIFEST.json`
  - `A` `docs/V2-更新说明-20261113.md`
  - `M` `llms.txt`
  - `A` `src/D_插件/armor-llm.armor-core.mjs`
  - `A` `src/D_插件/armor-llm.armor.md`
  - `A` `src/D_插件/armor-llm.lib.index.js`
  - `A` `src/D_插件/armor-llm.package.json`
  - `A` `src/D_插件/armor-llm.proxy.mjs`
  - `A` `src/D_插件/dsh-local-web.index.js`
  - `A` `src/D_插件/dsh-local-web.package.json`
  - `A` `src/D_插件/dsh-style-assets.README.md`
  - `A` `src/D_插件/dsh-style-assets.index.js`
  - `A` `src/D_插件/dsh-style-assets.package.json`
  - `M` `src/D_用户Profile/cordis.patch-脱敏.yml`
  - `M` `给外部AI的开场话术.txt`
- 本版提交 SHA：`git rev-parse v2`；改动记录同步维护在 `VERSIONS.md` 与仓库 tags 页。

## v1 · 2026-11-11 16:43:05 +08:00 · 初始版：WriterX Hermes 改编版架构快照 47 文件 + 仓库根六件套 + 自包含单文件包 + 开场话术 + 版本记录，供外部 AI 看全貌并指导升级

- 标签：`v1` ｜ 基线 commit（上一版）：`bf69ea4e9` ｜ 密钥终检：**0 命中** ｜ 纳入 **47** 文件 / 排除 **0**
- 本版有意义的改动 **5** 项（A 新增 / M 修改 / D 删除 / R 改名）：
  - `A` `03_怎么改.md`
  - `A` `README.md`
  - `A` `WriterX-Hermes-自包含包.md`
  - `A` `llms.txt`
  - `A` `给外部AI的开场话术.txt`
- 本版提交 SHA：`git rev-parse v1`；改动记录同步维护在 `VERSIONS.md` 与仓库 tags 页。

