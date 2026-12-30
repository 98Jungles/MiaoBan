<div align="center">
  <img src="MiaoBan.png" width="108" alt="喵伴的橘白小猫">
  <h1>喵伴 · MiaoBan</h1>
  <p>在桌面养一只猫，陪你专心做事，也陪你休息一会儿。</p>
  <p><a href="https://github.com/98Jungles/MiaoBan/releases/tag/v3.0.0-preview.1"><strong>下载 3.0 预览版</strong></a>　·　<a href="#使用前须知">使用前须知</a>　·　<a href="https://github.com/98Jungles/MiaoBan/issues">反馈问题</a></p>
</div>

![从九只原画小猫中选择伙伴](Adoption.png)

### 选一只小猫，给它取个名字

糯米爱吃鱼饼，奶盖喜欢贴贴，黑糖是个小夜猫。九只小猫各有性格。你可以随时换猫，它们会分别保留自己的昵称和成长手记。

- **平时陪在桌面上**　轻点打开助手，长按摸摸头，拖动小猫换个位置。右键打开「喵伴中心」，投喂、接球、聊天或哄它睡觉。
- **忙起来时少打扰**　从「安静陪伴」「恰到好处」「活泼好动」中选择，也能分别关闭主动聊天、散步和追鼠标。需要专心时可临时安静一小时。
- **工作久了伸个懒腰**　安排专注计时、待办、喝水和休息提醒。电脑变慢时可以查看 CPU 与内存占用，找出值得检查的应用。

| 我的猫咪 | 成长手记 |
| :---: | :---: |
| ![布偶猫奶盖吃鱼饼](Center-cat.png) | ![一周互动和最近的陪伴记录](Center-journal.png) |

上图为 macOS 界面和示例记录。也可以查看 [Windows 与 Linux 共用界面预览](Desktop-Home.png)。不同系统的控件和窗口行为略有差异。

## 下载与启动

> **3.0 预览版**　macOS 已在 Apple 芯片上完成隔离启动验证。Windows 和 Linux 为实验性预览，尚未在各自原生系统上完成安装、启动、升级和卸载验收。请勿覆盖已有版本，使用前先备份重要记录。

| 平台 | 下载 | 启动方式 |
| --- | --- | --- |
| macOS 14+，Apple 芯片或 Intel | [通用版 ZIP](https://github.com/98Jungles/MiaoBan/releases/download/v3.0.0-preview.1/MiaoBan-3.0.0-preview.1-macOS-Universal.zip) | 解压并打开「喵伴 3.0 预览版」。菜单栏中带数字 3 的爪印可以找回小猫 |
| Windows 10 / 11 x64 | [Windows ZIP](https://github.com/98Jungles/MiaoBan/releases/download/v3.0.0-preview.1/MiaoBan-3.0.0-preview.1-Windows-x64.zip) | 完整解压到新的可写目录，双击 `MiaoBan3.exe`。首次运行需联网，按提示确认下载运行环境 |
| Linux x86_64 | [Linux tar.gz](https://github.com/98Jungles/MiaoBan/releases/download/v3.0.0-preview.1/MiaoBan-3.0.0-preview.1-Linux-x86_64.tar.gz) | 准备 CPython 3.12，在图形桌面的终端解压并进入目录，执行 `./MiaoBan3`，按提示确认下载依赖 |

在 [发布页](https://github.com/98Jungles/MiaoBan/releases/tag/v3.0.0-preview.1) 选择对应平台的安装文件，可用 [SHA-256 校验清单](https://github.com/98Jungles/MiaoBan/releases/download/v3.0.0-preview.1/SHA256SUMS.txt) 检查下载是否完整。GitHub 自动生成的两个 **Source code** 压缩包只有本仓库的说明和图片。

## 使用前须知

- **系统兼容性**　Mac 版使用本地临时签名，尚未公证。Windows 启动器未签名，可能需要 Microsoft Visual C++ x64 运行库。请遵守系统安全提示。Linux 需要 glibc 2.28+、Qt 所需图形库和中文字体。Wayland 下窗口移动、置顶和切换应用会受桌面环境限制，小猫可能原地踏步。
- **首次联网**　Windows 经你确认从 Python 官网获取嵌入式运行时。Windows 和 Linux 从 PyPI 获取固定版本的 Qt 绑定和系统监测依赖，并核对下载摘要。请完整保留解压目录。详细版本见[第三方软件与来源](THIRD_PARTY.md)。
- **本地记录**　3.0 使用独立存档，不自动迁移 2.1 的数据。已有 3.0 预览版用户会沿用同一系统上的预览存档，请先退出旧的预览进程。应用在本机处理鼠标位置、空闲时长和系统负载，不保存聊天原文。确认转为待办的文字会保存。
- **备份**　从「喵伴中心 → 数据备份」导出。JSON 备份含明文待办，请妥善保存。Mac 和 Windows / Linux 的备份格式不同。卸载或删除文件前先确认备份可用。
- **发布范围**　本仓库提供成品、说明和界面截图，未公开喵伴工程源码。Windows 和 Linux 包使用编译后的 Python 字节码。编译产物仍可能被逆向分析。

反馈时请写明系统版本、喵伴版本、操作步骤、预期结果和实际表现。截图请遮住姓名、电脑路径、应用列表等个人信息，勿上传存档、备份或凭据。
