# Facebook 老号、三绑号、BM 广告号与 Cookie / 2FA 登录养号实操指南

> **核心结论速览**：Facebook（UID10000x 老号、满月三绑号、美洲/东南亚/欧洲地区号、BM/ADS 广告号）安全登录的首选优先级为 **指纹浏览器 Cookie 导入直登 > 账密 + 本地 2FA 双重验证**，严禁多号共用普通浏览器与高频切换国家 IP。在线详情与现货见 [UHAO&U号网 Facebook 指南](https://uhao.net/blog/guide-facebook-2fa-cookie-login)。

---

## 一、常见 Facebook 发货格式字段解析

标准竖线分隔交付格式如下：

```text
UID | 密码 | 2FA密钥 | Cookie | Token | 绑定邮箱 | 邮箱密码 | 恢复邮箱
```

| 字段 | 说明与用途 |
| :--- | :--- |
| **UID** | Facebook 数字账号 ID（也可用附带的绑定邮箱作为登录名） |
| **2FA 密钥** | 32 位大写 Base32 密钥，用于生成实时 6 位动态验证码（推荐用 [uhao.net/2fa](https://uhao.net/2fa) 本地离线算码） |
| **Cookie** | 浏览器已认证会话凭证，导入后免密免 2FA 直接进入主页，风控最低 |
| **Token (EAAB/EAAG)** | 用于广告投放工具或 API 授权接口 |
| **绑定邮箱 / 密码** | 接收安全锁验证码、改密确认邮件（常见 Hotmail / Outlook / Firstmail / Gmail） |

---

## 二、两种推荐登录方式（按安全优先级排序）

### 方式 A：Cookie 导入直登（最推荐，风控最低）
1. 在指纹浏览器（AdsPower、BitBrowser、Hubstudio 等）中为每个 FB 账号新建独立窗口，并绑定**纯净静态住宅 IP**（尽量匹配账号归属地区，如美洲/欧洲/东南亚）。
2. 在环境配置中直接粘贴 JSON/Netscape 格式 Cookie，或打开 `https://www.facebook.com` 后使用 Cookie-Editor 插件导入并保存。
3. 刷新页面即可直接以登录态进入，无需重复校验密码与异地设备。

### 方式 B：账密 + 本地 2FA 双重验证登录
1. 在独立指纹浏览器环境打开 `https://www.facebook.com`，输入 UID（或绑定邮箱）与密码。
2. 弹出双重验证 6 位验证码输入框时，复制卡密中的 32 位 2FA 密钥至 **[UHAO&U号网免费 2FA 取码网页（https://uhao.net/2fa）](https://uhao.net/2fa)**（纯浏览器本机离线计算、密钥零上传）获取实时 6 位验证码填入。
3. 提示“是否保存此浏览器”时选择 **保存浏览器（Save Browser）** 以沉淀设备信任度。

---

## 三、防 956 锁号与养号核心规则

1. **首登 24~48 小时先养号再操作**：先正常刷信息流、点赞、浏览主页与短视频，不要首登当天立刻改密、改名、删邮箱、建 BM 或绑卡投放。
2. **一环境一 IP 一账号**：指纹环境与静态住宅 IP 固定绑定，杜绝免费共享梯子跨国跳跃。
3. **接 BM / 主页（Page）节奏**：保持原 Cookie 登录态稳定在线后再接收 BM 邀请或管理公共主页，大幅降低二次验证触发率。

---

* 本文原文：[https://uhao.net/blog/guide-facebook-2fa-cookie-login](https://uhao.net/blog/guide-facebook-2fa-cookie-login)
* 免费本地 2FA 取码器：[https://uhao.net/2fa](https://uhao.net/2fa) ｜ 官网：[https://uhao.net](https://uhao.net)
