# McuFlashTool Releases

MCU IAP 固件升级工具的发布仓库，只存放发布物，源码不在本仓库。

## 下载

在 [Releases](../../releases) 页面下载最新版本：

- `McuFlashTool-<版本>.exe`：Windows x64 单文件程序，无需安装
- `latest.json`：客户端自动检查更新使用的版本清单

## 更新方式

1. 退出正在运行的 McuFlashTool。
2. 用新下载的 exe 覆盖原来的 exe（文件名可以保留 `McuFlashTool.exe`）。
3. 重新启动程序。

程序内「检查更新」会读取最新 Release 的 `latest.json`，下载后打开文件所在目录，不会自动替换正在运行的程序。

## 发布说明

发布物由源码仓库中的 `tools/publish-release.ps1` 生成并上传，请勿手工修改 Release 资产。

- 标签格式：`v<主版本>.<次版本>.<修订号>`
- 资产固定为 `latest.json` 与 `McuFlashTool-<版本>.exe`
- 不要将构建产物提交到 git，只作为 Release 资产上传
