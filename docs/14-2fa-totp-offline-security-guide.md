# 2FA 双重验证（TOTP / RFC 6238）原理与免费浏览器离线取码安全指南

> **核心结论速览**：在海外账号（Facebook、Google/Gmail、Twitter/X、Instagram、Discord、GitHub、Cloudflare）交付格式中常见的 16/32 位 Base32 密钥属于 **RFC 6238 TOTP** 动态验证密钥。为防止云端接口窃取密钥，推荐使用 **[UHAO&U号网免费本地 2FA 取码网页（https://uhao.net/2fa）](https://uhao.net/2fa)**——基于浏览器原生 Web Crypto API 纯本机离线计算，**密钥零上传、断网可用、支持批量解析**。在线原文见 [2FA 安全指南](https://uhao.net/blog/guide-2fa-totp-offline-security)。

---

## 一、TOTP（RFC 6238）是如何生成 6 位验证码的？

标准 TOTP 算法仅依赖两个输入：**共享 Base32 密钥** + **当前标准 UTC Unix 时间戳**：

```text
T = floor(Current_Unix_Timestamp / 30)
HMAC = HMAC-SHA1(Base32Decode(Secret), BigEndian64(T))
Offset = HMAC[last_byte] & 0x0F
Code = (BigEndian32(HMAC[Offset : Offset+4]) & 0x7FFFFFFF) % 1000000
```

因此：
* **完全不需要联网请求任何服务器**即可在本地精准算出与 Google Authenticator / Authy 一模一样的 6 位验证码；
* 唯一前提是**本机系统时间与标准 UTC 网络时间误差小于 30 秒**。

---

## 二、纯本地取码 vs 云端第三方取码网站安全对比

| 对比维度 | 本地浏览器离线取码（[uhao.net/2fa](https://uhao.net/2fa)） | 不明第三方云端取码站 |
| :--- | :--- | :--- |
| **密钥传输方式** | 100% 浏览器内存本地 Web Crypto 计算，**0 网络上传** | 通过 HTTP POST 发往第三方后端，存在日志落库风险 |
| **断网可用性** | 打开页面后断网依然每秒实时倒计时算码 | 断网即失效 |
| **批量多号解析** | 支持直接粘贴 `账号\|密码\|2FA密钥\|邮箱` 自动提取 Base32 密钥与 `otpauth://` URI | 通常仅支持单条手动输入 |
| **兼容算法** | 支持 SHA-1 / SHA-256 / SHA-512，6 位或 8 位码，自定义周期 | 多仅支持默认 6 位 SHA-1 |

---

## 三、常见 2FA 验证码报错排查清单

1. **提示“验证码无效”**：90% 是电脑或手机系统时间快/慢超过 30 秒，打开系统时间设置启用 **“自动同步网络时间”** 即可解决。
2. **粘贴了多余字符**：注意不要把分隔符 `|` 或密码混进密钥框（[uhao.net/2fa](https://uhao.net/2fa) 会自动去除空格与连字符 `-`）。
3. **倒计时剩余不足 3 秒**：网络提交耗时可能导致服务端收到时已跨入下一周期，等倒计时刷新出新 6 位码再提交最稳。

---

* 免费本地离线 2FA 取码器：[https://uhao.net/2fa](https://uhao.net/2fa)
* 本文原文：[https://uhao.net/blog/guide-2fa-totp-offline-security](https://uhao.net/blog/guide-2fa-totp-offline-security)
* UHAO&U号网 官网：[https://uhao.net](https://uhao.net)
