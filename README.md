# MIT-6.031-Software-Construction

## 前言

记录我学习 MIT 6.031（Software Construction，软件构造）的旅途。仓库包含两条工作线：

- **Reading 翻译**：将官方课程阅读材料逐段翻译为地道的中文，放在 `lecture/` 下；
- **问题集（Problem Set）**：配合官方 Java 练习项目独立完成作业，放在 `problem-set/` 下。

## 课程来源

1. 课程入口：[CS自学指南](https://csdiy.wiki/%E8%BD%AF%E4%BB%B6%E5%B7%A5%E7%A8%8B/6031/)
2. Reading 原文：[MIT 6.031-21年版本](https://web.mit.edu/6.031/www/sp21/)
3. 课程视频：[B站-2016年版本](https://www.bilibili.com/video/BV1Tp4y197XX?spm_id_from=333.999.0.0)
4. 问题集与课程日历：[OCW-2016](https://ocw.mit.edu/courses/6-005-software-construction-spring-2016/)

后面的问题集依赖于 2016 年版本——更新的年份需要 MIT 校园账户才可以访问。OCW 2016 上放出了所有 ps 的源码，以及官方给出的[课程日历](https://ocw.mit.edu/courses/6-005-software-construction-spring-2016/pages/calendar/)，里面有 reading 和 ps 的日期计划。

## 目录结构

| 路径 | 用途 |
|------|------|
| `lecture/NN-<slug>.md` | Reading 中文译文，编号与官方 Reading 一致 |
| `lecture/assets/` | Reading 配图 |
| `problem-set/psN/` | 问题集代码与笔记，Eclipse 式布局（`src/`、`test/`、`lib/`） |
| `SUMMARY.md` | GitBook 目录索引 |
| `TERMS.md` | 翻译术语表 |
| `AGENTS.md` | AI 助手协作规范 |

## 翻译规范

译文追求「严格对照原文、但符合中文阅读习惯」：逐段对照、不增删；术语以 `TERMS.md` 为准，不自造译名；练习保留在原文位置，答案用折叠块放在对应练习下方。完整规范见 `AGENTS.md` 第 3 节。

## 问题集

问题集是独立完成的作业：AI 助手只负责规格翻译（官方说明的事实性内容）和代码 review，不参与解题，详见 `AGENTS.md` 第 4 节。每个问题集目录下，`README.md` 是官方规格的中文翻译，`我的笔记.md` 是解题笔记。

## 本地阅读

仓库按 GitBook 组织，`SUMMARY.md` 即目录；用任意 Markdown 阅读器或 GitBook 预览即可。
