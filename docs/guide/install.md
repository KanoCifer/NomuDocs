---
title: "安装 Nomu"
description: "Nomu 安装教程：紫鸟浏览器插件中心、Chrome Web Store 与 Edge 加载项三条路径，含安装步骤、紫鸟按店铺环境分配、首次登录与常见问题排查。"
---

# 安装 Nomu

Nomu 已上架紫鸟浏览器插件中心、Chrome Web Store 与 Edge 加载项商店。三条路径装的是同一个扩展，登录的是同一个 Nomu 账户。

落地页上点「添加到浏览器」，下拉里就是这三条。

## 方式一 紫鸟浏览器

::: tip 为什么首推紫鸟
更新最快，中国卖家使用风险最低。插件装在店铺环境里，多店铺团队按需分配，不必把所有店铺都开一遍；员工权限走紫鸟的白名单与权限管控。
:::

紫鸟里可以**按店铺环境安装**：每个店铺是独立环境，Nomu 分配到哪几家店，就只出现在那几家店的环境里。

### 1. 打开 Nomu 的插件页

```
https://appstore.ziniao.com/plugin/detail/16312716825135/Nomu-Tool-for-Noon.html
```

### 2. 在紫鸟里安装

- 打开紫鸟浏览器，进入「管理 → 应用程序 → 获取更多插件」打开插件中心
- 搜索「Nomu - Tool for Noon」并安装

### 3. 分配店铺

在插件中心的「分配店铺」里勾选要用 Nomu 的店铺环境。没分配到的店铺看不到这个插件，之后随时可以在「分配店铺」或企业管理的应用管理里增减。

::: tip 团队场景
插件装在店铺环境里，多账号之间互不影响。给员工开权限时走紫鸟的员工白名单与权限管控，只授权必要的人安装或配置。

紫鸟的每个店铺环境各自存一份数据：一个店铺里配好的店铺设置，不会自动出现在另一个店铺环境里。需要在多个环境之间共用同一套配置，用[云端配置同步](./config-sync)：在一个环境「上传到云端」，另一个环境「下载到本地」。
:::

## 方式二 Chrome Web Store

### 1. 打开商店页面

在浏览器里访问 Nomu 的 Chrome Web Store 页面：

```
https://chromewebstore.google.com/detail/nomu/idfojgkppleknejhenmggcnnnmdglaik
```

也可以在[落地页](https://nomu.kanocifer.chat)的「添加到浏览器」下拉里直接选 Chrome 跳转。

### 2. 点击「添加至 Chrome」

在商店页面点 **添加到 Chrome**，浏览器会弹窗确认。

### 3. 确认权限并安装

核对弹窗里列出的权限，点 **添加扩展程序** 完成安装。

### 4. 固定到工具栏（推荐）

安装完成后，点浏览器工具栏的拼图图标，把 Nomu 固定住，随时能打开概览面板。

## 方式三 Edge 加载项

只在 Edge 里安装，Chrome 商店的安装走上面的[方式二](#方式二-chrome-web-store)。两条路装出来是同一个扩展。

### 1. 打开商店页面

在 Edge 里访问 Nomu 的加载项页面：

```
https://microsoftedge.microsoft.com/addons/detail/gbdnikdgfnfhflelbdehaeghhocadpeo
```

也可以在[落地页](https://nomu.kanocifer.chat)的「添加到浏览器」下拉里直接选 Microsoft Edge 跳转。

### 2. 点击「获取」

在商店页面点 **获取**（英文界面是 Get），Edge 会弹窗确认。

### 3. 确认权限并安装

核对弹窗里列出的权限，点 **添加扩展** 完成安装。

### 4. 固定到工具栏（推荐）

安装完成后，点浏览器工具栏的拼图图标，把 Nomu 固定住。

## 装好之后 登录 Nomu 账户

在扩展的「账户」页[注册](https://nomu.kanocifer.chat/register)并登录 Nomu。详见[账户与 AI 积分](./account)。

上架还需要你在浏览器里登录自己的 Noon 店铺 —— Nomu 直接用你已登录的会话工作，不需要 Noon 的密码或密钥。

## 常见问题

### 商店页打不开？

确认当前浏览器是 Chrome、Edge 或其他基于 Chromium 的内核。Firefox / Safari 暂时不在支持范围。Edge 的加载项页面在 Chrome 里打开会提示「与浏览器版本不兼容」——那个页面本来只能在 Edge 里用，按[方式三](#方式三-edge-加载项)换到 Edge 即可。

### 紫鸟浏览器怎么装？

见上面的[方式一](#方式一-紫鸟浏览器)：在紫鸟插件中心搜索「Nomu - Tool for Noon」安装，然后在「分配店铺」里勾选要用 Nomu 的店铺环境。

### 怎么更新到最新版？

Chrome 与 Edge 都会自动更新已安装的扩展。也可以在 `chrome://extensions`（Edge 是 `edge://extensions`）里打开「开发者模式」后点 **检查更新** 立即拉取。店铺设置与批次数据保存在浏览器本地，更新不会丢。

## 其他问题

[获取支持](./support)
