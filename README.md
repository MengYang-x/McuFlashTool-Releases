# McuFlashTool Releases

MCU IAP 固件升级工具的发布仓库，只存放发布物，源码不在本仓库。

## 下载

在 [Releases](../../releases) 页面下载最新版本：

- `McuFlashTool-<版本>.exe`：Windows x64 单文件程序，无需安装

## 更新方式

1. 退出正在运行的 McuFlashTool。
2. 用新下载的 exe 覆盖原来的 exe（文件名可以保留 `McuFlashTool.exe`）。
3. 重新启动程序。

程序内「检查更新」会读取 `main` 分支的 `latest.json`，下载后打开文件所在目录，不会自动替换正在运行的程序。

> 部分办公网无法直接打开 github.com 网页，但 `raw.githubusercontent.com` 与 Release 资产下载域名可用。
> 因此程序内的检查更新走这两个域名，不依赖网页域名。

## 版本清单

客户端读取的固定地址：

```
https://raw.githubusercontent.com/MengYang-x/McuFlashTool-Releases/main/latest.json
```

`latest.json` 由源码仓库的 `tools/publish-release.ps1` 在发布时自动提交，请勿手工修改；raw 域名有几分钟缓存，发布后生效可能有延迟。

## 发布说明

发布物由源码仓库中的 `tools/publish-release.ps1` 生成并上传，请勿手工修改 Release 资产。

- 标签格式：`v<主版本>.<次版本>.<修订号>`
- Release 资产固定为 `McuFlashTool-<版本>.exe`
- 清单放在 `main` 分支，指向该次 Release 的资产 API 地址
- 不要将构建产物提交到 git，只作为 Release 资产上传
