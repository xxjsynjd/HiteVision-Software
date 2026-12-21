# 鸿合软件 · HiteVision Software

鸿合（HiteVision）原厂产物档案库。仓库名用的就是厂商自己的口径——官网栏目叫「鸿合软件下载」，产品叫「鸿合白板软件」，不是自造的概念。

这个仓库装两块东西：

| 板块 | 内容 | 入口 |
|---|---|---|
| **安装包档案** | 10 个原厂 Windows 安装包（交互教学、白板、配套工具、幼教），带 SHA256 与 PE 元数据 | [`software/`](software/) · [`manifest.json`](manifest.json) |
| **HiteBoard Pro 完整历史** | 鸿合白板 HiteBoard Pro 的完整 git 历史（2 个 commit、22 个文件、681 MB），以 1.42 GB bundle 形式保存在 Release | [docs/HiteBoardPro-archive.md](docs/HiteBoardPro-archive.md) |

## 安装包档案

按产品线分四类，每个版本一个目录：

```
software/
├── 01-交互教学/
│   ├── 鸿合π6/6.2.312/
│   └── HongHe-Pi-Interactive/8.3.2/
├── 02-白板/
│   ├── HongHe-Whiteboard/1.0.1711.145/
│   └── HiteTouchPro/8.3.3/
├── 03-配套工具/
│   ├── 投屏接收端/3.1.6/
│   ├── 课堂评价/1.0.201/
│   ├── 媒体中心/1.0.1/
│   ├── 微课工具/8.3.0/
│   └── 通用工具/8.3.3/
└── 04-幼教/
    └── 鸿合幼教软件/8.0.3/     ← 待补
```

### 清单

| 分类 | 产品 | 版本 | 大小 | SHA256（前16位）|
|---|---|---|---|---|
| 01-交互教学 | 鸿合π6 | 6.2.312 | 391.67 MB | `599e79c9dbbe4f14` |
| 01-交互教学 | 鸿合π交互教学软件（PC端） | — | 1293.63 MB | `467364a74f483b9f` |
| 02-白板 | 鸿合白板 | 1.0.1711.145 | 707.95 MB | `ea0e647c60a34574` |
| 02-白板 | 鸿合白板软件（HiteTouchPro） | 8.3.3 | 294.12 MB | `b53e605915f59a33` |
| 03-配套工具 | 鸿合投屏接收端 | — | 208.97 MB | `070df3c0d7bdb231` |
| 03-配套工具 | 鸿合课堂评价 | 1.0.201 | 82.79 MB | `cd38cf349e972477` |
| 03-配套工具 | 鸿合媒体中心 | 1.0.1 | 61.93 MB | `c9380e73a574f9f3` |
| 03-配套工具 | 鸿合微课工具 | 8.3.0 | 57.42 MB | `95c34b06a3ea5583` |
| 03-配套工具 | 鸿合通用工具（HiteTools） | 8.3.3 | 8.0 MB | `1654694aec48ff17` |
| 04-幼教 | 鸿合幼教软件（光盘整包，RAR5） | 8.0.3 | 783 MB | `b1d1fe02d47fa2d9` |

安装包本身体积过大（单个最大 1.29 GB），不进 git 对象库，全部挂在 [Releases](../../releases) 里；本仓库只保存目录结构、说明和 `manifest.json`（含全量 SHA256、字节数、PE 产品名/版本/公司/machine）。

### Release 资产名对照

GitHub 会把非 ASCII 资产名转成下划线，所以下载链接里的文件名和产品不是一一对应，按下表认：

| 下载文件名 | 产品 | 版本 |
|---|---|---|
| `HitePai6_windows_6.2.312.20260312.exe` | 鸿合π6 | 6.2.312 |
| `HongHe-Pi-Interactive_8.3.2.exe` | 鸿合π交互教学软件 | 8.3.2 |
| `HongHe-Whiteboard_1.0.1711.145.exe` | 鸿合白板 | 1.0.1711.145 |
| `HiteTouchPro_8.3.3.exe` | 鸿合白板软件 | 8.3.3 |
| `HongHe-Cast-Receiver_3.1.6.exe` | 鸿合投屏接收端 | 3.1.6 |
| `ClassEvaluationPro.exe` | 鸿合课堂评价 | 1.0.201 |
| `HitemcPresenterPro.exe` | 鸿合媒体中心 | 1.0.1 |
| `HongHe-MicroLesson_8.3.0.exe` | 鸿合微课工具 | 8.3.0 |
| `HiteTools.exe` | 鸿合通用工具 | 8.3.3 |
| `HitePreschool_8.0.3.rar` | 鸿合幼教软件光盘整包 | 8.0.3 |

### 核验

- 文件类型：全部 `PE32 executable (GUI) Intel 80386, for MS Windows`，`MZ` 头完整；
- 版本信息：从 PE 资源段 `VS_VERSION_INFO` 直接读取，产品名与文件名互相印证（例如 `HitemcPresenterPro.exe` 的产品名其实是「鸿合媒体中心」）；
- 字节数：与服务器 `Content-Range` 总长或手机源文件逐字节一致。

### 来源

- 官方下载站 <https://pie.hitecloud.cn/pie>。它是前端 SPA，直链形如
  `https://appmarket.hitecloud.cn/appMarket/package/<日期>/<32位hash>/<文件名>.exe`，
  单连接限速约 1 MB/s，但限速是按连接算的，分段并行可以跑到 8 MB/s 以上。
- 部分包来自手机本地留存件（同渠道历史下载），已与官网版本号交叉核对。

## 幼教光盘包说明

官网只提供整张光盘的 RAR（`HitePreschool.rar`，820,997,367 字节），里面是 `autorun` + `AutoPlay/` 素材 + `HiteMain/` 十个安装组件，结构与白板 HiteBoard Pro 光盘完全一致：

| 组件 | 产品 | 版本 | 大小 |
|---|---|---|---|
| `HitePreschool.exe` | 幼教主程序 | 8.0.3 | 78.9 MB |
| `HHTPIE.exe` | 幼教软件 PC 端 | 8.0.3 | 16.3 MB |
| `HiteTouchPro.exe` | 鸿合白板软件 | 8.3.2 | 265.9 MB |
| `HiteCamera.exe` | 鸿合视频展台 | 8.3.2 | 106.4 MB |
| `ClassEvaluationPro.exe` | 鸿合课堂评价 | 1.0.2 | 88.9 MB |
| `HitePPTHelper.exe` | 鸿合演示助手 | 8.3.2 | 87.7 MB |
| `HiteBridge.exe` | 鸿合多屏互动 | 8.3.2 | 81.5 MB |
| `HiteCenter.exe` | 鸿合消息中心 | 8.3.2 | 12.3 MB |
| `HiteCommon.exe` | 公共组件 | 1.0.0 | 9.0 MB |
| `HiteDriver.exe` | 鸿合驱动 | 20.06.03 | 21.9 MB |

**已知瑕疵**：光盘内 `AutoPlay/Images/Autorun.png`（23,462 字节）数据残缺，`unar` 解压报 `Attempted to read more data than was available`，无法解出。它是自动播放界面背景图，不参与安装。原始 RAR 已完整留存。

## 许可

本仓库仅做原厂安装包的归档与哈希留存，不修改、不反编译、不再分发修改版。所有软件著作权归鸿合科技（HiteVision）所有，仅供技术研究与兼容性验证使用。
