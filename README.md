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
- **dotnet10** — .NET 10.0.17 Runtime（kindlehf：armv7 硬浮点 / glibc 2.20 / 32 位 time_t；含 `dotnet` 命令行、hostfxr、Microsoft.NETCore.App 10.0.17）(`kindlehf`)
- **dotnet11** — .NET 11.0.1 Runtime（kindlehf：armv7 硬浮点 / glibc 2.20 / 32 位 time_t；含 `dotnet` 命令行、hostfxr、Microsoft.NETCore.App 11.0.1 与随包 OpenSSL 3.0.18；安装后在 `/usr/bin/dotnet` 创建符号链接）(`kindlehf`)
- **fastfetch** — Fastfetch 2.73.1 系统信息展示工具（kindlehf：armv7 硬浮点 / glibc 2.20 / 32 位 time_t；安装后在 rootfs 创建真实 `/usr/bin/fastfetch` 包装脚本；KUAL 菜单提供版本/演示/自检，默认演示使用无 logo、无 ANSI 颜色的 e-ink 友好输出）(`kindlehf`)
- **git** — Git 2.56.1（kindlehf：armv7 硬浮点 / glibc 2.20 / 32 位 time_t；交叉编译；内附 libcurl 8.24.0 + OpenSSL 3.0.18 与 Mozilla 公共 CA 证书包，支持 HTTPS；安装后在 rootfs 创建真实 `/usr/bin/git` 包装脚本；KUAL 菜单提供版本信息/自检）(`kindlehf`)
- **ncmdownloader** — NetEase Music Downloader 1.17.0 (`kindlehf`)
- **pscompletions** — PSCompletions 8.1.0 PowerShell 补全模块（kindlehf：armv7 硬浮点 / glibc 2.20 / 32 位 time_t；`psc`/`psc-menu` 交叉编译；安装 PowerShell 模块到 pwsh 的 XDG 模块目录，并在 rootfs 创建真实 `/usr/bin/psc` 与 `/usr/bin/psc-menu` 包装脚本；KUAL 菜单提供版本信息/自检/更新补全库）(`kindlehf`)
- **pwsh** — PowerShell 7.7.1（基于 kindlehf .NET 11.0.1 运行时，随包 OpenSSL 3.0.18，`libpsl-native.so` 以 kindlehf g++ 重编；安装后在 rootfs 创建真实的 `/usr/bin/pwsh` 包装脚本，兼容 KOReader 等程序的 `access(X_OK)` 检查；默认 `profile.ps1` 将 `XDG_CONFIG_HOME`/`XDG_DATA_HOME`/`XDG_CACHE_HOME` 指向 `/mnt/us/extensions/pwsh` 下持久化目录；KUAL 菜单提供版本信息/演示/自检）(`kindlehf`)
- **pwsh76** — PowerShell 7.6.11 独立包（内嵌 kindlehf .NET 10.0.17 运行时，与 pwsh 7.7 共存；安装后在 rootfs 创建真实的 `/usr/bin/pwsh76` 包装脚本）(`kindlehf`)
- **qq** — GtkQQ 0.1.8（扫码登录 + 文字消息收发 + 聊天分页/日期分隔/未读持久化/失败重发 + 好友群组列表切页修复/失败重试 + 好友与群组搜索 + 聊天记录搜索）(`kindlehf`)
- **starship** — Starship 1.28.1 提示符（kindlehf：armv7 硬浮点 / glibc 2.20 / 32 位 time_t；安装后在 rootfs 创建真实 `/usr/bin/starship` 包装脚本，兼容 KOReader 等程序的 `access(X_OK)` 检查；KUAL 菜单提供版本/演示/自检；支持 PowerShell 与 bash hook）(`kindlehf`)
- **wine** — Wine 11.0（kindlehf：armv7 硬浮点 / glibc 2.20 / 32 位 time_t；armhf Unix 侧 + armv7 Windows PE 侧交叉编译；在 Kindle X11 上运行 32 位 Windows 控制台/GUI 程序；winex11.so 已打 WM_NAME 回退补丁，窗口用 KIWI 命名可直接到前台全屏；WINEPREFIX 建在 tmpfs /mnt/kfxcache/wineprefix；`kpm launch wine` 启动内置 GUI 演示）(`kindlehf`)

```sh
;kpm install coolapk
;kpm install dotnet10
;kpm install dotnet11
;kpm install fastfetch
;kpm install git
;kpm install ncmdownloader
;kpm install pscompletions
;kpm install pwsh
;kpm install pwsh76
;kpm install qq
;kpm install starship
;kpm install wine
```
