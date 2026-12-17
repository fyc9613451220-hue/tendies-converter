# tendies ↔ tendiex 转换器

一个 Windows 免安装的壁纸包格式转换工具：把 `.tendies` 加密成 `.tendiex`，或把 `.tendiex` 解密回 `.tendies`，用于制作和测试 iOS 锁屏动态壁纸包。

> **软件安装包请到 [Releases 发行页](https://github.com/fyc9613451220-hue/tendies-converter/releases) 下载**；仓库中只保留源码、构建脚本、说明文档和校验文件。

> 本仓库只包含转换器软件源码与构建脚本，**不包含任何受版权保护的壁纸、漫画或字体素材**；请只转换自己拥有合法使用权的内容。

## 下载与运行

Windows 免安装单文件（当前版本 `v1.0.0`）：

| 文件 | 说明 |
| --- | --- |
| [`TendiesConverter-v1.0.0-Windows-x64.exe`](https://github.com/fyc9613451220-hue/tendies-converter/releases/latest/download/TendiesConverter-v1.0.0-Windows-x64.exe) | 双击即可运行，无需安装 Python；即原来的 `tendies转换器.exe` |
| [`SHA256SUMS.txt`](https://github.com/fyc9613451220-hue/tendies-converter/releases/latest/download/SHA256SUMS.txt) | 发行包 SHA-256 校验值 |

> Windows 版未做代码签名，首次运行可能被 SmartScreen 或杀毒软件提示，请确认文件来自本仓库 Releases 后选择「更多信息 → 仍要运行」。

## 功能特性

- **双向转换**：`.tendies` → `.tendiex` 加密；`.tendiex` → `.tendies` 解密，自动识别文件方向。
- **拖放与批量**：把文件直接拖进窗口，或点击拖放区 /「选择 / 上传文件…」一次选多个。
- **密码灵活**：加密时密码可以留空，自动生成 10 位随机密码并显示出来；解密时必须填写当时加密使用的密码。
- **不覆盖文件**：输出文件保存在原文件同目录，遇到重名自动避让，不覆盖已有文件。
- **标准格式**：生成标准 WinZip AES-256（PBKDF2-HMAC-SHA1×1000、AES-CTR、AE-2、HMAC-SHA1-80）加密 ZIP，与 `.tendiex` 使用同一底层格式；只对包内文件加密 / 解密，不修改包内文件内容。
- **命令行模式**：同时支持命令行调用，便于脚本批量处理。

## 使用方法

1. 双击打开转换器（Releases 下载的文件名为 `TendiesConverter-v1.0.0-Windows-x64.exe`，即原来的 `tendies转换器.exe`）。
2. 把 `.tendies` 或 `.tendiex` 文件直接拖进窗口，或点击拖放区 /「选择 / 上传文件…」（支持一次选多个）。
3. 列表会自动识别方向：`.tendies` → 加密为 `.tendiex`，`.tendiex` → 解密为 `.tendies`。
4. 填写密码：**加密**时留空会自动生成 10 位随机密码并显示出来；**解密** `.tendiex` 时必须填写当时加密用的密码。
5. 点击「开始生成」，输出文件保存在原文件同目录，不覆盖已有文件。
6. 需要预览效果时，可到 [壁纸机型模拟器](https://github.com/fyc9613451220-hue/ios-wallpaper-simulator) 打开生成的 `.tendiex`，在弹窗里输入生成时使用的密码（或自动生成的密码）即可预览。

命令行用法（可选）：

```bat
TendiesConverter-v1.0.0-Windows-x64.exe encrypt 输入.tendies 输出.tendiex 密码
TendiesConverter-v1.0.0-Windows-x64.exe decrypt 输入.tendiex 输出.tendies 密码
```

## 从源码运行

要求 Python 3.10+。

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python src\tendies_convert.py
```

命令行调用源码：

```powershell
python src\tendies_convert.py encrypt 输入.tendies 输出.tendiex 密码
python src\tendies_convert.py decrypt 输入.tendiex 输出.tendies 密码
```

## 构建 Windows 可执行文件

运行 `build_converter.bat`，产物输出到 `dist\tendies转换器.exe`（发布到 Releases 时文件名为 `TendiesConverter-v1.0.0-Windows-x64.exe`）。脚本会自动安装 `pycryptodome`、`tkinterdnd2` 和 `pyinstaller`。

## 目录结构

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── build_converter.bat
├── SHA256SUMS.txt
├── 使用说明.txt
└── src/
    └── tendies_convert.py
```

> 编译好的 `.exe` 不提交进 Git 仓库，统一放在 GitHub Releases 发行页；本地打包时由上述脚本生成到 `dist\` 目录。

## 相关项目

- **壁纸机型模拟器**（Windows / macOS）：预览 `.tendies` / `.tendiex` 在 iPhone、iPad 多机型上的显示效果，并提供转换器入口 → [fyc9613451220-hue/ios-wallpaper-simulator](https://github.com/fyc9613451220-hue/ios-wallpaper-simulator)

## 说明与已知限制

- `.tendiex` 为加密壁纸包，需要提供正确密码才能解析；忘记密码无法恢复，本工具不提供破解或绕过密码的功能。
- 只做格式层面的加密 / 解密，不修改包内文件内容；请只转换自己拥有合法使用权的内容。
- Windows 预编译包未签名，可能出现系统或杀软误报。

## 第三方依赖与许可

本项目使用以下开源组件，版权归各自作者所有，具体条款以其发布仓库为准：

- [Python](https://www.python.org/) / Tkinter — PSF License
- [PyCryptodome](https://github.com/Legrandin/pycryptodome) — BSD-2-Clause / Public Domain
- [tkinterdnd2](https://github.com/Eliav2/tkinterdnd2) — MIT License
- [PyInstaller](https://github.com/pyinstaller/pyinstaller) — GPL-2.0-or-later with bootloader exception

## 许可

本项目采用 [MIT License](LICENSE)。