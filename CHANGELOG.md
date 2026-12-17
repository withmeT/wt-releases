# 版本记录

## v0.1.1 — 2026-12-17

- 发行压缩包附带 `windows.ps1`，与 `wt.exe` 同目录，Windows 采集页启动接收服务时直接读取。
- Windows 本机采集脚本：修复在 PowerShell 4.0（如 Server 2012 R2）下 `iex` 执行时因 BOM 导致的 `#`/`param` 报错；旧系统缺少 Defender / Device Guard 命名空间时静默回退，不再输出警告。
- Windows 本机采集接收服务：上报请求体上限提升到 64MB，修复较大报告上传时报 `413 Payload Too Large`。
- Windows 远程采集：单条命令超时后不再强停远程运行空间导致后续命令全部失败，改为重建会话后继续执行。
- Windows 远程采集模板（v4.0）：SMB 相关命令在 SmbShare 模块不可用时回退到 `net share` / 注册表查询，SMB 会话查询超时调整为 30 秒。
- 修复 Windows 上打开结果目录/文件时路径显示为 `\\?\C:\...` 且提示 “Not allowed to open path” 的问题，返回前端的路径统一去掉 verbatim 前缀。

## v0.1.0 — 2026-12-10

首个公开发行的 Windows 版本。

- 任务工作台：按任务 ID 组织采集，结果统一保存到任务输出目录。
- Linux/SSH 采集：单台、批量、Excel 导入，命令模板预览与执行，支持失败主机补采。
- 数据库采集：MySQL、Redis、Oracle、PostgreSQL、SQL Server。
- 中间件采集：从 SSH 采集结果推导 nginx / tomcat 实际程序、配置与日志路径。
- 网络设备采集：华为、华三、锐捷等设备的 SSH/Telnet 交互式采集。
- Windows 采集：本地接收服务配合目标机执行。
- 离线脚本采集：生成脚本离线执行，导入时校验 SHA-256 并统计采集完整度。
- 证据截图：按设备名与设备 IP 归档，支持设备分组调整。
- 资产台账：采集结果自动回写，按 IP 匹配资产，命名为「设备名 (IP)」，展示各模块采集状态与异常统计。
- 采集模板管理：本地 SQLite 模板库，支持按类型筛选、复制、编辑、启停，执行记录命令快照。
- 网络探测：Ping 扫描、路由追踪、端口扫描。
- 连接加密记录：SSH、网络设备、数据库和 Windows 远程采集都会把会话实际使用的加密协议/套件写入结果 JSON 的 `crypto` 字段；MySQL/PostgreSQL/SQL Server/Oracle/Redis 同时记录服务端会话加密状态与相关配置。SQL Server 额外通过 TDS 握手探测补齐实际协商的 TLS 版本与套件；Windows 采集会探测 RDP 将协商的套件，并可读取目标机 Schannel 事件获取真实 RDP 会话的加密套件，便于等保「远程管理加密」核查。
- 凭据加密：采集到的密码用 RSA-OAEP(SHA-256) 加密后写入 `credentials.enc.jsonl`，记录带公钥指纹；发行包附 `decrypt.bat` / `decrypt_credentials.py` 解密工具，支持替换为自己的公钥。
- 发行包不再包含数据库文件，`data\tasks.db` 首次启动时自动生成并导入内置模板。
