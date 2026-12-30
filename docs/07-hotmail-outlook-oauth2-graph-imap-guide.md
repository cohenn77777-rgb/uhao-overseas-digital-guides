# Hotmail / Outlook OAuth2（Graph API / IMAP / POP3）与海外邮箱收件教程

> **核心结论速览**：微软已全面关闭 Hotmail / Outlook 个人邮箱的传统纯账密 Basic Auth IMAP/POP3 登录。目前主流耐用邮箱分为 **Hotmail/Outlook OAuth2（含 `client_id` 与 `refresh_token`，支持 Graph API / OAuth2 IMAP）** 与 **Firstmail（支持网页/IMAP 永不封号验证）**。在线原文见 [UHAO&U号网海外邮箱教程](https://uhao.net/blog/guide-hotmail-outlook-oauth2-email)。

---

## 一、Hotmail / Outlook OAuth2 发货格式详解

典型 OAuth2 交付格式如下：

```text
邮箱地址----密码----Refresh_Token----Client_ID
```

| 字段 | 用途说明 |
| :--- | :--- |
| **邮箱地址 / 密码** | 网页端 `https://outlook.live.com` 基础凭据 |
| **Refresh_Token** | OAuth2 长期刷新令牌，用于无感换取 `access_token` 收取邮件，无需网页登录 |
| **Client_ID** | 微软应用客户端 ID，与 `Refresh_Token` 配套使用 |

---

## 二、通过 Microsoft Graph API / OAuth2 自动收件流程

1. **换取 Access Token**（POST 请求微软 OAuth2 令牌端点）：
   ```http
   POST https://login.microsoftonline.com/consumers/oauth2/v2.0/token
   Content-Type: application/x-www-form-urlencoded

   client_id=<Client_ID>&grant_type=refresh_token&refresh_token=<Refresh_Token>&scope=https://graph.microsoft.com/Mail.Read
   ```
   *(若采用 OAuth2 IMAP/POP3 通道，将 `scope` 设为 `https://outlook.office.com/IMAP.AccessAsUser.All offline_access` 并通过 XOAUTH2 认证连接 `outlook.office365.com:993`。)*
2. **拉取最新验证码邮件**（Graph API）：
   ```http
   GET https://graph.microsoft.com/v1.0/me/messages?$top=10&$orderby=receivedDateTime desc
   Authorization: Bearer <Access_Token>
   ```
3. **现成客户端推荐**：Thunderbird（雷鸟邮件客户端）与主流跨境自动化工具均已原生支持 OAuth2，直接导入 `client_id` + `refresh_token` 即可稳定收信。

---

## 三、Firstmail 海外邮箱收件说明

* **网页直登地址**：`https://firstmail.ltd/webmail/login/`
* **IMAP/POP3 已默认激活**：支持直接使用任意标准邮件客户端（Foxmail、Thunderbird、Python `imaplib`）按账密连接收件，适合注册各类海外社媒与工具账号。
* **选型建议**：部分对免费域名敏感的项目建议先单买少量测试可收件后再批量采购；主力长期账号优先选择 **Hotmail / Outlook OAuth2（12–36 月老号 / Trusted Graph）** 或 **Gmail 老号**。

---

* 本文原文：[https://uhao.net/blog/guide-hotmail-outlook-oauth2-email](https://uhao.net/blog/guide-hotmail-outlook-oauth2-email)
* UHAO&U号网 官网：[https://uhao.net](https://uhao.net)
