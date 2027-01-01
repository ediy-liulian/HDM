# Hui Download Manager

Hui Download Manager（简称 HDM）是 EDIY工作室开发的下载管理器，支持 Windows 桌面端、Android 客户端、浏览器扩展，以及 fnOS 与 Docker 分发形态。

当前公开版本为 **1.0.0 正式版**。Windows 安装包与程序本体已做受信代码签名，发布者为「南京慧呗智能科技有限公司」；fnOS 的 x86 与 ARM 安装包均已完成开发者签名，可在飞牛应用中心校验来源。SmartScreen 或浏览器仍可能因下载量少弹出信誉提示，请在官网核对 SHA-256 后放行。

## 下载

- 产品主页：<https://hdm.ediy.net/>
- 下载与校验：<https://hdm.ediy.net/download.html>
- 1.0.0 校验清单：<https://hdm.ediy.net/updates/SHA256SUMS-1.0.0.txt>

Android 客户端、Windows 安装包/绿色版、浏览器扩展和 fnOS / Docker 包的版本与下载入口以官网下载页为准。

## 平台与形态

| 平台 | 状态 |
|---|---|
| Windows 桌面端 | 1.0.0 正式版，已签名 |
| Android 客户端 | 1.0.0 正式版（versionCode 16），支持 Android 9 及以上 |
| 浏览器扩展 | 1.0.0，支持 Chromium / Edge / Firefox |
| fnOS | 1.0.0，提供 x86 与 ARM 签名包 |
| Docker | 1.0.0 镜像包 |
| macOS / Linux 桌面端 | 暂未发布正式分发包 |
| iOS | 仅保留多系统授权席位，暂无独立客户端 |

## 功能概览

- HTTP / HTTPS、BT / 磁力、HLS / DASH 下载，支持分段、断点续传、限速、代理与多源合并
- 浏览器接管、网页媒体嗅探、站点抓取与 aria2 兼容接口
- 多设备同步任务与常用设置；不同步已下载文件或分片
- Pro 远程下载：手机端把链接发到同一授权下的电脑、飞牛或 Docker 设备
- Android 独立下载引擎、官方插件与精简 ffmpeg 转封装

完整能力清单、使用说明书与常见问题见官网。

## 许可

本软件为专有软件，使用受 [最终用户许可协议](LICENSE.txt) 约束。本仓库用于公开产品说明与版本信息，不提供源代码。软件包含的开源组件遵循各自许可证，完整清单见安装包 `许可/` 目录或软件「关于」页。

## 联系

- 客服邮箱：13002501616@163.com
- 版权：EDIY工作室 <https://www.ediy.net>
