# KuGouConverter · 酷狗音乐格式转换器

<p align="center">
  <img src="resources/icons/app.png" alt="KuGouConverter" width="128" height="128"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-blue.svg" alt="Version"/>
  <img src="https://img.shields.io/badge/Qt-6.10+-green.svg" alt="Qt"/>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4.svg" alt="Platform"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License"/>
</p>

Windows 桌面端的酷狗加密音频解密工具：读取本机缓存的 KGM / KGMA / VPR 文件，去壳解密后写出可直接播放的音频。

基于 Qt 6（qmake + C++17）开发，界面为浅色主题 + 深色文件列表，支持批量导入、后台线程转换、进度与取消。

## 仓库状态

**本仓库不再提供可执行程序（exe / 安装包），需自行编译运行；仓库后续将停止更新并转为只读 / 归档，功能迭代迁移至新仓库。**

原因：作者 GitHub 账号曾被封禁，申诉后已解封；此后不再发布构建产物。

感谢每一位使用者的下载、反馈与支持，是大家让这个小工具走到了今天。祝各位听歌愉快。

## 功能

- 批量导入：`＋ 添加文件`、`＋ 添加文件夹`（导入该目录下全部酷狗音频）、或把文件直接拖到文件列表
- 文件列表：文件名 / 格式 / 大小 / 状态，单条删除或一键清空，重复文件自动去重
- 转换：后台子线程执行，界面不卡死；进度条显示已完成文件数，状态栏显示当前文件；随时可取消
- 输出：默认写入程序同级 `output/` 目录，也可自选；转换完成后一键打开输出目录
- 界面：浅色窗口 + 深色文件列表（表头酷狗蓝 `#00A0E9`，操作按钮绿色 `#1DB954`）

## 格式支持

| 输入格式 | 状态 | 说明 |
| --- | --- | --- |
| KGM | 支持 | 早期加密格式 |
| KGMA | 支持 | 高清加密格式 |
| VPR | 支持 | VIP 加密格式 |
| KGG | 未实现 | 已预留接口，依赖密钥库支持；文件列表会标记为「不支持」，转换必然失败 |

输出为**解密后的原始音频流，不做任何重新编码**。界面上的「输出格式」只决定写出文件的后缀名，不改变码率与编码：

- KGM / VPR 按惯例解密后为 MP3 码流 → 选 `MP3`
- KGMA 按惯例解密后为 FLAC 码流 → 选 `FLAC (无损)`

后缀与实际内容不一致时，多数播放器会因格式不匹配而报错。

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows 10 / 11 x64 |
| 开发工具链 | Qt 6.10（qmake）+ MSVC 2019 / 2022 x64 |
| 运行内存 | 4 GB 以上 |
| 磁盘空间 | 约 100 MB（源码 + 构建产物） |

## 从源码构建

### 1. 获取源码

```bash
git clone https://github.com/Alootcold/KuGou-kgg-kgm-kgma_Converter.git
cd KuGou-kgg-kgm-kgma_Converter
```

### 2. 编译

用 Qt Creator 打开 `KuGouConverter.pro`，选择 **Release + MSVC 64-bit** 套件，构建。

产物路径由 `.pro` 中的 `DESTDIR` 决定：Release 输出到 `release/`，Debug 输出到 `build/`。

### 3. 部署 Qt 运行时

程序脱离 Qt 开发环境运行需要一并带上运行库。仓库根目录提供了 `deploy.bat`（`deploy.ps1` 为同功能 PowerShell 版本），首次使用请把其中的 Qt 路径改成本机安装位置：

```bat
"C:\Qt\6.10.2\msvc2022_64\bin\windeployqt.exe" --release KuGouConverter.exe
```

或手动执行：

```cmd
cd release
"C:\Qt\<版本>\<套件>\bin\windeployqt.exe" --release KuGouConverter.exe
```

### 4. 生成安装包（可选）

用 Inno Setup 打开 `KuGouConverter.iss`。脚本顶部的 `MyAppSourceDir` 是作者本机的绝对路径，需要改成本机项目目录；编译后输出到 `installer/KuGouConverter_Setup_v1.0.0.exe`。

## 使用

1. 点击 `＋ 添加文件` 或 `＋ 添加文件夹` 选择文件，也可直接把文件拖到文件列表区域
2. 在「输出格式」中选择 `FLAC (无损)` 或 `MP3`，确认「输出目录」（默认 `程序同级/output`）
3. 点击 `开始转换`；进度条与状态栏显示当前进度，中途可点 `取消` 中止
4. 转换完成后点 `打开` 直达输出目录，用任意播放器播放

列表中的「状态」列会显示 `待转换` / `不支持` / `未知`；KGG 文件会被标记为「不支持」。

## 已知限制

- KGG 尚未实现，转换必然失败
- 只解密不转码：码率、编码、采样率均保持原样
- 输出文件沿用源文件名，输出目录中的同名文件会被直接覆盖
- 转换失败的条目不会单独报错，结束时统一提示「转换完成: 成功 X 个, 失败 Y 个」

## 项目结构

```
KuGou-kgg-kgm-kgma_Converter/
├── src/
│   ├── main.cpp                 # 程序入口
│   ├── mainwindow.cpp/.h/.ui    # 主窗口与界面布局
│   ├── decrypt/                 # 解密模块
│   │   ├── kgm_decrypt.cpp      # KGM / KGMA / VPR 解密
│   │   ├── kgm_mask_table.cpp   # 解密掩码表
│   │   ├── kgg_decrypt.cpp      # KGG 预留接口（未实现）
│   │   └── crypto_util.cpp      # 加解密辅助函数
│   ├── ui/                      # 界面组件
│   │   ├── filewidget.cpp       # 文件列表（表格 / 删除 / 拖拽）
│   │   ├── convertthread.cpp    # 转换线程
│   │   ├── progresspanel.cpp    # 进度面板
│   │   ├── dropzone.cpp         # 拖放区
│   │   └── stylesheet.cpp       # 主题样式
│   ├── models/filemodel.cpp     # 表格数据模型
│   └── utils/                   # 文件 / 音频信息 / 字符串工具
├── resources/
│   ├── icons/                   # 应用图标
│   └── qss/                     # 样式表（default.qss / dark.qss）
├── resources.qrc                # Qt 资源索引
├── KuGouConverter.pro           # qmake 工程文件
├── KuGouConverter.iss           # Inno Setup 安装包脚本
├── deploy.bat / deploy.ps1      # windeployqt 部署脚本
└── README.md
```

## 贡献

欢迎提交 Issue 与 Pull Request。由于仓库后续将转为只读 / 归档，功能性改动请优先提交至新仓库，发布后会在此页更新链接。

## 许可证

本项目基于 MIT 许可证开源。

请仅处理你本人拥有或已获授权的音频文件，并遵守当地版权法规。

---

<p align="center">Made with ❤️ for music lovers</p>
