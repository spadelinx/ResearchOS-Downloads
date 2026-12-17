# ResearchOS · 个人科研工作台

Windows x64 桌面应用。用于管理科研项目、事务日历、稿件与投稿、期刊档案、文献阅读和地下水模拟实验。

## 下载与安装

[下载 RC12 安装包](https://github.com/spadelinx/ResearchOS-Downloads/releases/download/v0.1.0-rc.12/ResearchOS-0.1.0-rc.12-Windows-x64-setup.exe) · [查看所有版本](https://github.com/spadelinx/ResearchOS-Downloads/releases) · 下载发布附件中的 Windows x64 安装程序。系统需要 Microsoft Edge WebView2，应用已包含 Node.js 运行时。候选版未使用 Windows 代码签名证书。可使用 PowerShell 的 `Get-FileHash` 命令核对发布页列出的 SHA-256。

旧版用户请先退出应用，备份用户目录中的 `.researchos` 文件夹，包括主库和题录库。自定义数据库需单独备份。RC6 及之前版本需手动安装一次。若提示卸载旧版，请保留用户数据。旧版免安装用户请在升级后从开始菜单打开新版本。

## 更新

从 0.1.0-rc.7 开始，桌面应用会在启动时及运行期间每 24 小时检查一次更新。RC9 及以后可从侧栏「检查更新」手动检查或关闭自动检查，RC7、RC8 可从「数据管理」进入。发现新版后点击「下载更新」，完成校验后保存工作，再选择「退出并安装」。版本清单由独立的发布密钥签名，安装包在下载后和启动前均按清单校验。

RC11 增加项目视图、跨模块本地搜索及按稿件授权的投稿查询。应用支持内嵌访问 Web of Science、联合检索和按 DOI 去重。论文卡片可显示期刊影响因子、JCR 分区和中科院大小类分区。安装器会为新建和迁移的快捷方式指定独立图标。自 RC8 起，下载更新时优先使用 Windows 系统网络设置。RC7 如遇下载超时，请退出并备份后手动安装 RC12。

RC12 确认启动成功后，会清理本次临时安装包、升级助手和旧程序暂存文件。用户数据与数据库备份会保留。

应用内升级会先在数据库旁的 ResearchOS-Backups 目录备份主库和已有题录库，再退出并移走已知程序文件。新版启动时按需迁移，若安装或启动检查失败，将尝试回滚。请妥善保管未加密的本地备份。已在独立 Windows 测试账号验证 RC10 和 RC11 覆盖升级到 RC12。

## 数据说明

科研记录默认保存在本机。更新检查向 GitHub 请求公开版本信息，不发送项目、稿件和数据库内容。联网查刊和论文检索按功能使用 Crossref、OpenAlex、Semantic Scholar、PubMed 和 Web of Science，期刊指标来自 SCI365 公开页面。投稿追踪由用户按稿件启用。启用 WebDAV 后会向用户配置的服务器同步加密的主库业务记录。请妥善保管备份和独立加密口令。

本仓库只提供下载和更新信息。GitHub 自动生成的 Source code 压缩包仅包含此分发仓库的文件，不能用于安装。
