<div align="center">
  <img src="docs/assets/social-preview.png" alt="C4D Batch Pack：批量打包 Cinema 4D 工程、贴图与关联资源" width="100%">
  <h1>C4D Batch Pack</h1>
  <p>
    <strong>批量打包 Cinema 4D 工程、贴图与关联资源</strong><br>
    Batch save multiple Cinema 4D projects with assets into separate folders.
  </p>
  <p>
    <a href="https://www.maxon.net/zh/cinema-4d"><img src="https://img.shields.io/badge/Cinema_4D-2024.4_tested-00467C?style=flat-square" alt="Cinema 4D 2024.4 tested"></a>
    <a href="#运行环境"><img src="https://img.shields.io/badge/Python-2_%26_3-3776AB?style=flat-square" alt="Python 2 and 3"></a>
    <a href="#运行环境"><img src="https://img.shields.io/badge/Dependencies-None-2D9D78?style=flat-square" alt="No dependencies"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-737CE6?style=flat-square" alt="MIT License"></a>
    <a href="https://github.com/LLLLOOK/c4d-batch-pack/releases"><img src="https://img.shields.io/github/v/release/LLLLOOK/c4d-batch-pack?style=flat-square&amp;label=release" alt="Latest release"></a>
  </p>
  <p>
    <strong><a href="https://github.com/LLLLOOK/c4d-batch-pack/releases/latest/download/C4D-Batch-Pack.zip">下载插件</a></strong> ·
    <strong><a href="#快速开始">快速开始</a></strong> ·
    <strong><a href="#english">English</a></strong> ·
    <strong><a href="https://github.com/LLLLOOK/c4d-batch-pack/issues">反馈问题</a></strong>
  </p>
</div>

## 这个工具能帮你做什么

选一个文件夹，把里面的多个 `.c4d` 工程分别打包成「工程文件 + 贴图及关联资源」的独立文件夹。适合**交付客户、整理归档、转移到其他电脑或渲染机**，不用再逐个打开工程手动收集素材。

> 这是运行在 Cinema 4D 内部的 Python 脚本插件，不是独立软件。只调用 C4D 自带功能，无需用 pip 安装依赖。

## 功能一览

| 批量与选择 | 进度与结果 |
| --- | --- |
| **批量打包**：每个工程生成一个同名文件夹 | **实时进度**：显示阶段、数量、百分比和当前文件 |
| **自由勾选**：支持全选、全不选、点整行选择 | **安全停止**：当前工程保存完成后再停止 |
| **区间连选**：按住 Shift 点击首尾两行 | **缺失报告**：按工程列出缺失资源并保存报告 |
| **自然排序**：按 1、2、…、9、10 的顺序排列 | **结果统计**：完成后显示成功、失败和缺失数量 |

| 文件保护 | 异常检查 |
| --- | --- |
| **不覆盖原文件**：所有结果写入新建文件夹 | **失败标记**：半成品加「-打包失败」后缀，不擅自删除 |
| **同名自动避让**：已有同名文件夹时添加数字后缀 | **空壳检测**：输出工程异常小时标记失败，便于复查 |

## 打包后长什么样

```text
原文件夹/
├─ 场景01.c4d                 ← 原文件保留
├─ 场景02.c4d
├─ 场景01/                    ← 新生成的独立文件夹
│  ├─ 场景01.c4d
│  └─ tex/                    ← C4D 收集的贴图等资源
├─ 场景02/
│  ├─ 场景02.c4d
│  └─ tex/
└─ 打包报告.txt               ← 仅在发现缺失资源时生成
```

## 快速开始

### 1. 下载并安装

1. 点击上方的 **[下载插件](https://github.com/LLLLOOK/c4d-batch-pack/releases/latest/download/C4D-Batch-Pack.zip)**，解压 ZIP。
2. 把下面两个文件**一起**复制到 C4D 安装目录下的 `library\scripts` 中，可以单独建一个文件夹：
   - `自动打包插件.py`：插件本体
   - `自动打包插件.tif`：脚本菜单图标
3. 路径示例：`C:\C4D 2024.4.0\library\scripts\自动打包插件\`，请换成你自己的 C4D 安装目录。
4. 重启 C4D，在「脚本」菜单中找到并运行插件。

<details>
<summary>只想临时试一次，不想安装？</summary>

在 C4D 中打开「脚本 → 脚本管理器」，载入 `自动打包插件.py` 并运行即可。临时运行不会显示 `.tif` 菜单图标。

</details>

### 2. 选择工程

1. 在插件窗口中选择或粘贴工程文件夹路径。
2. 点击「刷新列表」，勾选要处理的工程；支持点击整行和 Shift 区间连选。
3. 如果直接点击「确定」而不刷新列表，会处理该文件夹第一层的全部 `.c4d` 文件。

### 3. 开始打包并检查结果

点击「确定」，等待进度窗口完成。若有缺失贴图，到原文件夹查看 `打包报告.txt`；若有「-打包失败」文件夹，请人工检查后再决定是否删除。

> **重要文件先备份。** 插件不会删除或覆盖原始工程，目标文件夹重名时会自动加数字后缀；第三方插件生成的特殊资源可能无法被 C4D 识别，请以实际输出和缺失报告为准。

## 运行环境

| 项目 | 说明 |
| --- | --- |
| Cinema 4D 2024.4 | 已实际使用验证 |
| R20 及其他版本 | 代码已做接口兼容，但仍请先用不重要的工程验证 |
| Python | 兼容 C4D 内置的 Python 2 / Python 3 |
| 额外依赖 | 无，只需要 C4D 自带的 `c4d` 模块 |
| 界面语言 | 目前为简体中文 |

## 常见问题

<details>
<summary>会把工程压缩成 ZIP 吗？</summary>

不会。输出结果是按工程分开的普通文件夹，方便直接检查、继续使用或自行压缩。

</details>

<details>
<summary>会递归处理子文件夹里的 C4D 工程吗？</summary>

不会。插件只扫描所选文件夹第一层的 `.c4d` 文件，避免把已经打包好的工程再次处理。

</details>

<details>
<summary>贴图丢失时怎么办？</summary>

先打开原文件夹中的 `打包报告.txt`，报告会按工程分组列出缺失资源。补齐资源后可重新打包；原文件不会被覆盖。

</details>

## 仓库结构

```text
c4d-batch-pack/
├─ 自动打包插件.py             # 插件本体
├─ 自动打包插件.tif            # 64 × 64 脚本菜单图标
├─ docs/assets/               # 仓库首页与分享封面
├─ LICENSE                    # MIT 开源协议
└─ README.md                  # 安装与使用说明
```

## English

**C4D Batch Pack** is a lightweight Python script for **Maxon Cinema 4D**. It uses Cinema 4D's native **Save Project with Assets** workflow to batch package multiple `.c4d` scenes, textures, and linked assets into separate folders. It is designed for project handoff, archiving, and moving scenes to another workstation or render machine.

**Features**

- Batch project packaging with per-project output folders
- File selection, Select All / None, and Shift-click range selection
- Live progress, safe stop after the current project, and result summaries
- Missing-asset reports grouped by project
- Collision-safe folder naming and non-destructive failure handling
- No third-party Python dependencies

**Quick start**

1. Download and extract the [repository ZIP](https://github.com/LLLLOOK/c4d-batch-pack/releases/latest/download/C4D-Batch-Pack.zip).
2. Copy `自动打包插件.py` and `自动打包插件.tif` together into `library/scripts/` inside your Cinema 4D installation folder. A dedicated subfolder is recommended.
3. Restart Cinema 4D and run the script from the Script menu.
4. Choose a folder, refresh the list, select the scenes, and click OK.

Tested with **Cinema 4D 2024.4**. Compatibility handling for other versions is included, but always test with non-critical projects first. The interface is currently in Simplified Chinese.

## 反馈与开源协议

遇到问题或有改进建议，欢迎提交 [Issue](https://github.com/LLLLOOK/c4d-batch-pack/issues)。如果这款工具帮你节省了整理工程的时间，也欢迎点一下仓库右上角的 **Star**，让更多人发现它。

本项目使用 [MIT License](LICENSE)：可自由使用、修改和商用，请保留版权声明。
