# 词汇本 · 多词库学习

> 一个**单文件、零构建**的英语词汇学习应用。
> 导入 `.docx` / `.pdf` / `.txt` 词表，自动联网补全释义，卡片式记忆；数据只存在本机。

[![Release](https://img.shields.io/github/v/release/geek-xin/vocabulary-notebook?label=release&color=ffd966)](https://github.com/geek-xin/vocabulary-notebook/releases/latest)
[![Release workflow](https://github.com/geek-xin/vocabulary-notebook/actions/workflows/release.yml/badge.svg)](https://github.com/geek-xin/vocabulary-notebook/actions/workflows/release.yml)

**在线使用：<https://geek-xin.github.io/vocabulary-notebook/>**

![书架](https://raw.githubusercontent.com/geek-xin/vocabulary-notebook/main/docs/images/home-dark.png)

## 三句话了解它

1. **整个应用就是一个 `index.html`** —— 约 190 KB（gzip 后 56 KB），含全部 HTML / CSS / JavaScript，没有构建步骤、没有后端、双击即用。
2. **词表导入后自动联网补全释义** —— 不内置词库，所以任何词表都能补，覆盖率不受词典收录限制，代价是首次需要联网。
3. **数据只存在你自己的浏览器里** —— 不上传任何服务器；代价是各设备之间不互通，需要用「分享」手动搬运。

## 快速导航

| 我想…… | 看这里 |
| --- | --- |
| 马上开始用 | [快速开始](快速开始) |
| 知道支持哪些词表格式、怎么导入 | [导入词表](导入词表) |
| 了解有哪些功能 | [功能一览](功能一览) |
| 解决遇到的问题 | [常见问题](常见问题) · [故障排查](故障排查) |
| 弄清数据存在哪、会不会上传 | [数据与隐私](数据与隐私) |
| 自己构建 APK / ipa | [构建与发版](构建与发版) |
| 了解内部设计 | [设计说明](设计说明) |

## 下载

| 平台 | 获取方式 |
| --- | --- |
| Web / PWA | 打开 <https://geek-xin.github.io/vocabulary-notebook/>，手机可「添加到主屏幕」 |
| Android | [vocabulary-notebook.apk](https://github.com/geek-xin/vocabulary-notebook/releases/latest/download/vocabulary-notebook.apk) |
| iOS | [vocabulary-notebook.ipa](https://github.com/geek-xin/vocabulary-notebook/releases/latest/download/vocabulary-notebook.ipa)（未签名，需自行签名） |
| 单文件 | [vocabulary-notebook.html](https://github.com/geek-xin/vocabulary-notebook/releases/latest/download/vocabulary-notebook.html) |

> 产物文件名固定不带版本号，上面的链接始终指向最新版。

## 本 Wiki 与仓库文档的分工

本 Wiki 面向**使用者**，按「遇到什么问题看哪页」组织。
仓库里的 `docs/` 面向**维护者**，记录架构取舍、版本历史与发版流程：

| 仓库文档 | 内容 |
| --- | --- |
| [design.md](https://github.com/geek-xin/vocabulary-notebook/blob/main/docs/design.md) | 当前架构与设计取舍 |
| [multi-platform.md](https://github.com/geek-xin/vocabulary-notebook/blob/main/docs/multi-platform.md) | 多端交付与验证边界 |
| [history.md](https://github.com/geek-xin/vocabulary-notebook/blob/main/docs/history.md) | 版本历史与踩坑记录 |
