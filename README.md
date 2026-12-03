# 批量签名 macOS

macOS 上的 IPA 批量注入工具，提供普通注入与 HBB 注入页面。

## 下载

在本仓库的 Releases 页面下载分享版 ZIP，解压后将 App 拖入“应用程序”。压缩包内附有完整安装和依赖说明。

## 系统要求

- Apple 芯片 Mac（M 系列），不支持 Intel Mac。
- 建议 macOS 26 或更新版本：部分内置组件要求 macOS 26。
- 部分功能需要安装 Apple Command Line Tools：在终端运行 `xcode-select --install`，按提示确认安装。
- 本 App 使用临时签名，未经 Apple 开发者签名及公证。首次打开时，确认来源可信后，按“系统设置 > 隐私与安全性”的提示操作。

## HBB

HBB 插件和 IPA 需自行准备，App 不包含它们。注入后的 IPA 需要重新签名，插件与微信版本的兼容性需自行验证。当前仅完成制作机器上的文件级测试，尚未在其他 Mac 或 iPhone 上完成完整验证。

## 致谢

感谢批量签名原项目的作者和贡献者，感谢 Netskao 开发的 injectipa，以及所有相关开源项目的作者。

感谢 [HBB 作者及团队](https://dylib.hbbx.top/) 提供 HBB 插件与在线注入工具。本项目与 HBB 团队无官方关联，HBB 插件请从其渠道自行获取。
