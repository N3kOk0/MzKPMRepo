# MzKPMRepo

MaoziMGT's Kindle Package Manager (KPM) repository.

## Add repository

KPM 的 Kindle 搜索框会丢弃带 `.` 的参数，`;kpm add-repo <URL>` 无法在搜索框里添加仓库；请先在 kterm / SSH 中执行：

```sh
/var/local/kmc/bin/kpm add-repo "https://n3kok0.github.io/MzKPMRepo/manifest.json"
/var/local/kmc/bin/kpm update
```

仓库添加成功后，搜索框里的 `;kpm install ...` 可以正常使用。

## Packages

- **coolapk** — Coolapk 0.4.3 (`kindlehf`)
- **ncmdownloader** — NetEase Music Downloader 1.17.0 (`kindlehf`)
- **qq** — GtkQQ 0.1.6（扫码登录 + 文字消息收发 + 聊天分页/日期分隔/未读持久化/失败重发 + 好友群组列表切页修复与失败重试）(`kindlehf`)

```sh
;kpm install coolapk
;kpm install ncmdownloader
;kpm install qq
```
