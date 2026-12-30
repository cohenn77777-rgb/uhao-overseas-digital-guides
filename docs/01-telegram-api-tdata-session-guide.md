# Telegram API 接码号、Tdata 桌面直登与 Session+JSON 协议号完整登录与防封指南

> **核心结论速览**：Telegram 成品号主要分为 **API 接码号**（适合手机/PC 手动登录）、**Tdata 直登号**（PC 便携版客户端免码直登）与 **Session+JSON 协议号**（适合 Telethon/Pyrogram 自动化与矩阵运维）。不同批次按账号注册年限分为 1–30 天新号、180 天+半年精养号与 365 天+一年老号。在线现货与完整原文见 [UHAO&U号网 Telegram 专区](https://uhao.net/blog/guide-telegram-api-tdata-session)。

---

## 一、三种主流交付格式对比

| 交付类型 | 典型交付格式 | 适用场景 | 推荐工具 |
| :--- | :--- | :--- | :--- |
| **API 接码号** | `手机号 \| API取码链接`（或附 2FA 二级密码） | 手机 App / Telegram Desktop 手动自用 | 官方 Telegram 客户端 + 浏览器 |
| **Tdata 桌面直登号** | `tdata.zip`（含 `tdata` 目录 + 可选 `2FA.txt`） | 电脑多开、运营团队快速上号 | Telegram Desktop Portable（便携版） |
| **Session + JSON 协议号** | `xxx.session` + `xxx.json`（含 `app_id`、`app_hash`、设备指纹） | 群控、采集、拉群、机器人自动化 | Telethon / Pyrogram / 专业 TG 营销工具 |

---

## 二、分类型详细登录步骤

### 方式 A：API 接码号登录
1. 准备好纯净海外代理节点（优先与手机号归属国一致，禁止使用被大量滥用的共享免费节点）。
2. 在 Telegram 官方客户端输入卡密中的完整国际号码（含区号如 `+1`、`+44`、`+62` 等）并发送验证码。
3. 在浏览器打开卡密提供的 **API 取码链接**，刷新页面即可看到最新 5 位登录验证码及二级密码（Cloud Password / 2FA）。
4. 填入验证码与二级密码即可完成登录。

### 方式 B：Tdata 桌面端免码直登
1. 从 Telegram 官网下载 **Telegram Desktop Portable（便携版压缩包）**，为每个账号建立独立文件夹（如 `TG_01/`、`TG_02/`）。
2. 解压卡密中的 `tdata` 文件夹，将其直接放入 `Telegram.exe` 同级目录下（注意不要嵌套成 `tdata/tdata`）。
3. 先配置好对应地区的代理（建议全局/分流至干净住宅 IP），再双击运行 `Telegram.exe` 即可免短信直接进入账号。

### 方式 C：Session + JSON 协议号接入
1. 确保工具读取 `.json` 文件中配套的 `app_id`、`app_hash`、`device`、`sdk`、`app_version` 等原始指纹参数，**切勿所有号共用同一套默认指纹**。
2. 为每个 Session 独立绑定 SOCKS5 代理（推荐一 IP 一号或一 IP 不超过 3 号）。
3. 首次连接先做轻度在线检查，不要一上线就批量群发或高频加人。

---

## 三、Telegram 新老号通用防封与养号建议

1. **新登 24~72 小时稳环境**：首登后保持设备在线、正常浏览频道与加入少量公开群，切勿刚登录就改用户名、改头像、修改二级密码或踢出原设备（原会话一般 24 小时后可安全清理）。
2. **禁止低质量共享梯子**：大量双向限制（SpamBot 禁言）甚至直接冻结，80% 来源于同一出口 IP 下已有批量违规账号。
3. **长期注册与接码需求**：如需自己用真实手机号注册新 TG 号或进行长期二次验证，可前往 [UHAO&U号网 SMS 接码平台（uhao.net/sms）](https://uhao.net/sms)，美/英/加/港/印尼/澳大利亚 **7 大地区全线支持 Telegram**。

---

## 四、常见问题排查（FAQ）

* **Q：Tdata 打开后提示需要重新输手机号？**
  * 检查是否把 `tdata` 解压成了双层目录（`tdata/tdata`），或本地已有另一个 Telegram 实例锁住了进程；便携版多开时请确保每个文件夹独立启动。
* **Q：新号刚登就提示只能给双向联系人发消息（双向限制）？**
  * 可先在客户端搜索 `@SpamBot` 查看限制原因并申诉，同时尽量选购 180 天+ / 365 天+ 精养老号或开通 Telegram Premium 提升抗风控权重。

---

* 本文原文与最新现货目录：[https://uhao.net/blog/guide-telegram-api-tdata-session](https://uhao.net/blog/guide-telegram-api-tdata-session)
* UHAO&U号网 官网：[https://uhao.net](https://uhao.net) ｜ Telegram 客服：[@ipzhuanjia](https://t.me/ipzhuanjia)
