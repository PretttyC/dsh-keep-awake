# dsh-keep-awake（DSH Desktop 修复版）

## 来源

本项目是 [bearice/dsh-keep-awake](https://github.com/bearice/dsh-keep-awake) 的 fork，基于上游 `v0.5.0`（提交 `bab5e5d`），版本号升至 `0.5.1`。

## 修复了什么

修复了在 DSH Desktop `0.3.0-rc.4` 中打开 设置 → 防休眠 后修改任一选项报错的问题：

```text
Config updates require a same-origin browser request.
```

原因：DSH Desktop 的界面由 `dsh-app://app` 提供，发往本机 Host 的请求由 Electron 主进程转发；转发时会移除 `Origin`、`Cookie`、`Sec-Fetch-Site` 并写入私有的 `dsh-desktop-session` 会话 Cookie。插件原有的同源校验只认浏览器 fetch 元数据，因此把 Desktop 的设置保存请求（`PUT /dsh-keep-awake/config`）误判为跨站请求并返回 403。

修复：在保留原有浏览器同源校验的前提下，额外接受带该私有会话 Cookie 的回环 Host 转发请求（该 Cookie 已由 Host 的 Web 服务先验证）。跨站 Origin、无 Cookie 的无元数据请求以及非回环 Host 请求仍然会被拒绝。
