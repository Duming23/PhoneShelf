# 收件栏

在手机和电脑之间传照片、文件和文字。两台设备连上同一个 Wi-Fi，或让电脑连上手机热点，就可以直接互传。电脑上的文件可以从屏幕边缘拖进聊天窗口。

## 下载

| 设备 | 安装包 | 系统 |
| --- | --- | --- |
| 电脑 | [下载 Windows 轻量版](https://github.com/Duming23/PhoneShelf/releases/latest/download/PhoneShelf-Setup-Lite.exe) | Windows 10 / 11 x64，.NET Framework 4.8 |
| 手机 | [下载安卓轻量版](https://github.com/Duming23/PhoneShelf/releases/latest/download/PhoneShelf-ARM64.apk) | Android 8 或更新版本，ARM64 |

[查看版本说明和校验文件](https://github.com/Duming23/PhoneShelf/releases/latest)

**只需下载上面对应设备的安装包，无需 GitHub 账号。** GitHub 自动生成的 Source code 压缩包仅包含这个发布页的资料。

已装旧版的用户请先右键电脑托盘图标，选「退出收件栏（同步继续）」，再运行 EXE。安卓直接打开 APK 覆盖安装。请保留应用数据，无需卸载。

## 第一次使用

1. 电脑上打开「收件栏」，点配对图标，在「设备与共享」里展开「添加设备 / 显示配对码」。
2. 在手机上点右上角的设备图标，再点「扫描电脑配对码」。核对设备 ID 后，在电脑上点「确认配对 · 独立收发」。
3. 在手机相册里选中一张图片，点「分享 → 收件栏」。也可以打开收件栏直接拍照投递。
4. 鼠标移到电脑屏幕边缘的细条上，把收到的图片拖到聊天窗口。找不到细条时，双击桌面的「收件栏」即可展开。

**分享安装链接即可。** 每台设备首次安装时都会创建自己的身份。请勿转发自己的配对码、配置目录或密钥。

只配对可信设备。手动发送图片、文件时，所有已配对且未暂停的文件接收设备都会收到。文字和拍照投递按指定设备发送。仅用于开发协作的连接不会收到日常文件。开发协作需另行开放项目和助手权限，审查通过可触发原项目的本地 Git 提交。

## 更新和隐私

从 3.34 起，应用运行时默认每 6 小时检查一次本仓库的最新正式版。旧版只需手动升级一次。更新保留已有配对、设置和文件。

- Windows 在收件栏空闲时自动安装并重启应用。可在「设置」里关闭「自动更新」或点「检查更新」。
- 安卓在非计费网络下自动下载，点「安装更新」后由系统请你确认。可在「设备与同步 → 应用更新」修改设置，也可手动下载。

检查和下载更新会访问 GitHub。更新请求无需账号，不上传收件内容、配对信息或设备密钥。更新包会进行签名清单和文件完整性校验。下载失败时可以继续使用当前版本。

### 常见问题

**Windows 提示未知发布者怎么办？** 当前 EXE 没有 Windows Authenticode 发布者签名。请核对下载地址和正式版中的 SHA256SUMS.txt。应用内更新会用内置公钥验证清单，再核对整个安装包。安卓也会核对包名和应用签名。

**文件存在哪里？** Windows 优先在 D 盘创建「手机收件栏」，没有 D 盘会尝试其他非 C 盘的本地 NTFS 磁盘。没有合适的盘时，会请你选位置。可在「设置」里更改。

**连不上怎么办？** 确认两端在同一网络，手机允许收件栏后台运行，电脑允许收件栏在受信任网络中通信。访客网络可能隔离设备。普通收发走本地连接，GitHub 仅用于获取更新。

## 第三方组件

- 同步引擎使用 [Syncthing v2.2.0 原始源码](https://github.com/syncthing/syncthing/tree/v2.2.0)，采用 [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/)。Windows 使用官方发布的未修改引擎。
- 安卓使用 [Syncthing-Fork](https://f-droid.org/packages/com.github.catfriend1.syncthingfork/) 2.2.0.2 的独立 ARM64 同步引擎，未修改。[构建项目与来源](https://github.com/researchxxl/syncthing-android)。
- 扫码使用 [ZXing Core 3.5.3](https://github.com/zxing/zxing/tree/zxing-3.5.3)，采用 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)。

本仓库仅用于分发收件栏安装包、更新校验信息和使用说明。

