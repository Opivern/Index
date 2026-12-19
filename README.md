# Opivern 项目索引

> 面向中文用户的实用工具与开源作品集。一项目一仓库，按领域分类，中文文档优先。

Opivern 收录个人多年积累的小型工具与作品，并按领域持续整理、更新。本仓库（原 `OpenPrepTools`）不再存放工具源码，而是作为 **Opivern 全部项目的索引入口**。

## 项目导航

### 文件与数据

| 项目 | 简介 |
|---|---|
| [ErrorFile](https://github.com/Opivern/ErrorFile) | 多格式损坏/无效文件检测 Python 库，已发布至 PyPI，支持按格式插件扩展 |
| [MD5Verifier](https://github.com/Opivern/MD5Verifier) | 基于 Tkinter 的文件 MD5 生成与完整性校验工具 |
| [DummyFileGenerator](https://github.com/Opivern/DummyFileGenerator) | 批量生成测试、演示用占位文件（伪文件）的命令行工具 |
| [FileOrganizer](https://github.com/Opivern/FileOrganizer) | 命令行文件整理工具：批量移动、重命名、备份与分配文件 |
| [PathCopier](https://github.com/Opivern/PathCopier) | 超轻量 Windows 资源管理器右键工具：复制文件名或完整路径，支持多选批量与 Windows 11 新式右键菜单（C11 + Win32） |

### 图书与阅读

| 项目 | 简介 |
|---|---|
| [EbookDataGetter](https://github.com/Opivern/EbookDataGetter) | 按 ISBN 查询图书元信息，并检索、整理图书书签 |
| [PDFLongImage](https://github.com/Opivern/PDFLongImage) | 将多页 PDF 批量拼接、导出为高分辨率长图 |

### 图像与音视频

| 项目 | 简介 |
|---|---|
| [NeteaseMusicDownloader](https://github.com/Opivern/NeteaseMusicDownloader) | 网易云音乐单曲下载器（需提供 `MUSIC_U` Cookie，仅支持单曲） |
| [VideoDownloader](https://github.com/Opivern/VideoDownloader) | 多平台视频下载器的界面源码存档（核心解析模块未公开，暂不可直接运行） |
| [ImageBinarizer](https://github.com/Opivern/ImageBinarizer) | 使用 Sauvola 算法把 PDF 文档图像转换为黑白二值图的核心模块（附命令行入口） |

### 安全与密码

| 项目 | 简介 |
|---|---|
| [KeyWeaver](https://github.com/Opivern/KeyWeaver) | 一次性密码生成与强度检测桌面工具，支持本地 API，完全离线 |
| [TokenGuardian](https://github.com/Opivern/TokenGuardian) | Windows 离线 2FA 验证器，支持 TOTP/HOTP 与本地加密存储 |

### 学习与教育

| 项目 | 简介 |
|---|---|
| [EduInsight（易见知学）](https://github.com/Opivern/EduInsight) | 深度考试分析与洞察系统：Go 后端 + Vue 3 前端，生成群体与个性化教学分析报告 |

### 历史与人文

| 项目 | 简介 |
|---|---|
| [Shijian（史鉴）](https://github.com/Opivern/Shijian) | 中华甲子历史年表：查询公元前 841 年至 1911 年的干支、朝代、帝王与年号信息 |

### 开发与效率

| 项目 | 简介 |
|---|---|
| [CodeNameTranslator](https://github.com/Opivern/CodeNameTranslator) | 代码变量名/函数名中英翻译与常见命名风格转换工具（本地 Web 界面） |
| [RestartExplorerLite](https://github.com/Opivern/RestartExplorerLite) | 超轻量 Windows 资源管理器重启工具：一键结束异常 explorer.exe 并恢复桌面与任务栏（C11 + Win32） |

## 维护状态说明

- **持续维护 / 可用**：代码与文档已整理，可正常获取或构建使用。
- **随缘维护**：依赖第三方站点或非公开接口（如 `EbookDataGetter`、`NeteaseMusicDownloader`），可能随外部变化失效，仅做必要修复。
- **源码存档**：只保留已公开的源码（如 `VideoDownloader` 仅含界面层），核心能力未公开时无法直接运行。

> 部分桌面工具保留了 Windows 7 兼容构建（见各仓库的 README 与发布工作流）；多数工具面向 Windows，部分支持跨平台。

## 关于原 OpenPrepTools 工具合集

- 原 `OpenPrepTools` 仓库已改名为 `Index`（即本仓库），旧地址 <https://github.com/Opivern/OpenPrepTools> 会自动重定向到此处。
- 原合集中的工具正在陆续拆分独立成仓；已拆分的工具见上方导航。
- 旧版代码、历史提交、旧标签与 Releases 仍保留在本仓库的 Git 历史中，可通过标签 `archive/prep-tools-final` 查阅转为索引之前的完整合集状态。

## 项目约定

- 一个项目一个仓库，仓库名采用英文 PascalCase；中文名称与说明优先。
- 发布标签遵循语义化版本 `v主版本.次版本.修订号`，如 `v1.2.0`。
- 新仓库默认提供中文 README、许可证、基础代码检查工作流。
- 各项目许可证可能不同（MIT / Apache-2.0 / GPL-3.0 等），以对应仓库内的 `LICENSE` 为准。

---

© Opivern · 作者：Hellohistory
