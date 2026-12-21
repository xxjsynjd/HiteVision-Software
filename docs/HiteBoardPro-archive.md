# 鸿合白板 HiteBoard Pro · 完整历史存档

这个仓库本身只有一个说明书。**真正的仓库（含 2 个 commit 的完整历史与全部文件）在 Release 附件里的 git bundle。**

## 为什么不在仓库里直接放文件

原仓库的对象总量 **1.32 GiB**，其中 4 个对象超过 GitHub 单文件 100 MB 上限：

| 文件 | 大小 |
|---|---|
| `558399 鸿合白板HiteBoardPro.zip`（首个 commit 里，后被解压） | 677.4 MB |
| `HiteBoard Pro/HiteBoard Pro.exe` | 280.1 MB |
| `Resource/Resource.exe` | 206.4 MB |
| `Dictionary/Dictionary.exe` | 184.5 MB |

Git LFS 免费额度是 1 GB 存储，装不下 1.32 GiB，所以改用 git bundle 保持历史逐字节原样。

## 恢复方法

```sh
# 1. 下载 Release 里的 HiteBoardPro-full-history.bundle（约 1.4 GB）
# 2. 校验（可选）
sha256sum HiteBoardPro-full-history.bundle
# ee60ace73b40be0345b9e06c90f957d764bf8384034dd9b10970e35e29d4e4d7

# 3. 校验完整性并克隆
git bundle verify HiteBoardPro-full-history.bundle
git clone HiteBoardPro-full-history.bundle HiteBoardPro
cd HiteBoardPro
git log --oneline
```

克隆出来的仓库和原始仓库完全一致，commit sha 不变：

```
fda706d 临时仓库   (2026-12-21 07:16:32 +0800)
37913d1 临时仓库   (2026-12-21 06:56:31 +0800)
```

也可当作远端挂到已有仓库上：

```sh
git remote add archive /path/to/HiteBoardPro-full-history.bundle
git fetch archive master
```

## 文件清单（工作区，22 个文件 / 681 MB）

```
558399 鸿合白板HiteBoardPro/HiteBoardPro/
├── HiteBoard Pro/HiteBoard Pro.exe          280.1 MB   主程序
├── Resource/Resource.exe                    206.4 MB   资源组件
├── Dictionary/Dictionary.exe                184.5 MB   词典组件
├── autorun.exe / autorun.inf                 2.2 MB   光盘自启动
├── AutoPlay/                                          自动播放素材
│   ├── Audio/{Click1,High1}.ogg
│   ├── Buttons/*.btn                    （6 个）
│   ├── Images/new autorun jpg-new_*.jpg （2 张）
│   └── autorun.cdd                            0.8 MB
├── 投影机写码软件/{投影机写码软件V02.exe, hht.ini}
└── 用户手册 ×4（交互式多功能 / 红外 / 电磁 / 光学影像）.pdf
```

## 关于这份存档的来龙去脉

- 原始仓库在手机上（`/sdcard/Download/BaiduNetdisk/`，remote 指向本仓库（原名 `one-time-responstry`，2026-12-21 改名 `HiteVision-Software`）），commit 名为"临时仓库"。
- 手机上的对象库**本身是残缺的**：`Dictionary.exe` 与 `Resource.exe` 两个 blob 在 commit 时没写完（`.git/objects/pack/` 里留着 1.2 MB 的 `tmp_pack_duMZX6` 残骸）。
- 修复方式：从手机工作区取回这两个文件，`git hash-object` 算出的 sha1 与缺失 blob 完全一致
  （`9f2860c3…5980d` / `6eb9d7ac…19fb6`），用 `git hash-object -w` 写回对象库。
  未改写任何 commit，sha 全部保持原样。
- `git fsck --full` 现在零报错；`HiteBoard Pro.exe` 的 sha256 与手机端逐字节一致
  （`8c403aa87c439fd05f417decdeb4a00e267f57a70205e967e551dff1c64a9c99`）。

## 用途

逆向研究样本：鸿合（HiteBoard）交互式电子白板的完整安装目录，用于分析其课件格式与放映行为。
本存档仅作技术研究留存，软件著作权归原厂所有。
