# 喵伴 3.0 预览版 · 第三方软件与来源

## 首次启动

GitHub 的 Windows 和 Linux 引导包不内置 Python、Qt、PySide6、Shiboken6、psutil、ICU 或 Microsoft Visual C++ 运行库。所需第三方软件由用户在本机从官方来源另行取得，适用各自的许可。Mac 原生版不依赖这套 Python 和 Qt 运行环境。

- Windows x64 用户双击 `MiaoBan3.exe`。确认后，启动器从 [Python 官方站点](https://www.python.org/ftp/python/3.12.10/python-3.12.10-embed-amd64.zip) 获取 CPython 3.12.10 嵌入式运行时。参见 [Python 许可](https://docs.python.org/3.12/license.html)。
- Linux x86_64 使用本机 Python 3.12。在解压目录运行 `./MiaoBan3`。
- 两个平台都使用本机启动程序 `app/start.pyc`，按固定版本和校验值获取下列依赖。首次准备环境需要联网。下载站点会收到正常 HTTPS 文件请求涉及的网络信息，例如 IP 地址和请求的文件路径。下载依赖无需提交猫咪昵称、待办、聊天内容或电脑状态。

## 桌面运行依赖

| 软件 | 用途 | 版本与官方来源 |
| --- | --- | --- |
| PySide6 Essentials | Qt 桌面窗口、图形和交互 | [6.9.3 · PyPI](https://pypi.org/project/PySide6-Essentials/6.9.3/) |
| Shiboken6 | Python 与 Qt 之间的绑定支持 | [6.9.3 · PyPI](https://pypi.org/project/shiboken6/6.9.3/) |
| psutil | CPU、内存、进程、磁盘和电池等本机信息 | [7.1.3 · PyPI，BSD 3-Clause](https://pypi.org/project/psutil/7.1.3/) |

桌面版本使用动态加载的 Qt 开源运行库。版权归 The Qt Company Ltd. 和相关贡献者所有。参阅 [Qt 开源许可说明](https://www.qt.io/development/open-source-lgpl-obligations)、[GNU LGPL 第 3 版](https://www.gnu.org/licenses/lgpl-3.0.html)、[GNU GPL 第 3 版](https://www.gnu.org/licenses/gpl-3.0.html)和 [Qt 第三方软件声明](https://doc.qt.io/qt-6.9/licenses-used-in-qt.html)。适用许可赋予的修改、替换动态库及为调试此类修改而进行逆向工程等权利不受喵伴其他说明限制。

对应版本的上游源文件包括 [Qt Base 6.9.3](https://download.qt.io/archive/qt/6.9/6.9.3/submodules/qtbase-everywhere-src-6.9.3.tar.xz)、[Qt 6.9.3 其他子模块](https://download.qt.io/archive/qt/6.9/6.9.3/submodules/)和 [PySide6 与 Shiboken6 6.9.3](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.9.3-src/pyside-setup-everywhere-src-6.9.3.tar.xz)。Linux 依赖中的 [ICU 73.2](https://github.com/unicode-org/icu/blob/release-73-2/icu4c/LICENSE) 和 Windows 上的 [Microsoft Visual C++ 运行库](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)如适用，按各自许可使用。

## 预览版数据提醒

Windows 和 Linux 预览版在本机保存昵称、成长记录、待办、位置、偏好及自选的快捷启动路径。预览版的本地 JSON 存档、恢复点和手动导出的 JSON 备份均未使用应用层加密。聊天原文不会自动保存。若将聊天里的提醒建议确认为待办，相应待办正文会保存。请勿输入密码或敏感资料，也不要把存档、备份或进程列表附在公开问题报告里。
