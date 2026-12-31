---
title: 原生多模态与附件预算
description: 原生支持图片（内联 Base64 与外部 HTTP/HTTPS URL）、PDF 与文本文档输入，提供 SSRF 语法校验、四维附件预算与 ACID 内联/可扩展 Blob 持久化。
---

<!-- @author kongweiguang -->

Ja 在底层 `ja-ai` 与核心 `ja-core` 中原生支持**图片、PDF 与文本文档**多模态输入，并把格式校验（MIME + 魔数）、字节/数量预算、多租户外部 Blob 分离持久化以及压缩后自动脱离做成了统一闭环。

## 1. 支持的多模态内容块

| 内容块 | 对应模态 | 默认允许 MIME / 形态 |
| --- | --- | --- |
| `new ImageContent(base64Data, mimeType)` / `ImageContent.base64(base64Data, mimeType)` | `IMAGE` | 内联 Base64：`image/png`、`image/jpeg`、`image/webp`、`image/gif` |
| `ImageContent.url(url)` / `ImageContent.url(url, mimeType)` | `IMAGE` | 外部 HTTP(S) URL（MIME 可选，互斥于 Base64） |
| `DocumentContent(base64Data, mimeType, fileName)` | `PDF` | `application/pdf` |
| `DocumentContent(base64Data, mimeType, fileName)` | `TEXT_DOCUMENT` | `text/plain`、`text/markdown`、`text/csv`、`application/json` |

```java
import io.github.kongweiguang.ja.ai.model.DocumentContent;
import io.github.kongweiguang.ja.ai.model.ImageContent;
import io.github.kongweiguang.ja.ai.model.TextContent;
import io.github.kongweiguang.ja.ai.model.UserMessage;
import java.util.List;

UserMessage multimodal = new UserMessage(List.of(
        TextContent.of("请核对这两张收据截图与 PDF 发票上的总金额是否一致。"),
        ImageContent.base64(pngBase64, "image/png"),
        ImageContent.url("https://cdn.example.com/receipt.png", "image/png"),
        new DocumentContent(pdfBase64, "application/pdf", "invoice.pdf")));
session.prompt(multimodal);
```

### 外部 URL 图片安全校验与厂商支持矩阵

`ImageContent.url(...)` **完全绕过 `AttachmentBlobStore`**（不做字节拉取与 Blob 上传），在构造阶段由 **`ImageUrlValidator`** 执行**非阻塞 DNS 的纯语法 SSRF 校验**：

- 仅允许 `http` / `https` 协议（校验时归一化为小写，最大长度 `8192`），拒绝控制字符、空白以及超出 `1..65535` 的非法 TCP 端口；
- 拒绝 userinfo（`user:pass@`）、主机名中的 `%` 编码/zone ID、`localhost` / `*.localhost`；
- 拒绝非规范数字/简写 IPv4（十进制整数、十六进制、八进制或少于 4 段），并拦截私有、回环、链路本地/云元数据（`169.254.0.0/16`）、CGNAT（`100.64.0.0/10`）、组播、保留/TEST-NET IPv4/IPv6 地址段，以及特殊过渡 IPv6 地址：IPv4 映射 IPv6（`::ffff:0:0/96`）、IPv4 兼容 IPv6（`::/96`）、NAT64（`64:ff9b::/96`、`64:ff9b:1::/48`）、IPv4 转换（`::ffff:0:0:0/96`）、6to4（`2002::/16`）、Teredo（`2001:0000::/32`）和已废弃的 site-local（`fec0::/10`）；
- 在 `toString()`、摘要文本与 SSE 线事件中自动脱敏查询参数与 fragment（防止预签名 URL Token 泄露）；无法解析或 opaque 的输入在日志中统一返回 `<invalid-url>`。

| Provider 协议 | `ImageContent.url(...)` 映射 |
| --- | --- |
| OpenAI Chat Completions | `image_url.url` |
| OpenAI Responses | `input_image.image_url` |
| Anthropic Messages | `source.type = "url"` |
| Google Gemini | 在发起 HTTP 请求前快速失败并抛出 **`UNSUPPORTED_MEDIA`（`A0415`）** |

:::tip[实用建议：什么时候用多模态附件，什么时候走业务存储 + 工具？]
- **普通/大体积业务文件**（Excel、大日志、长 PDF、源代码等）：应保存在工作区或业务对象存储中，提示词里只放文件路径或文件 ID，由工具按需分页/检索读取；
- **`ImageContent.url(...)` 或内联附件**：仅用于需要模型**直接视觉理解**或**短文档**的多模态输入。
:::

## 2. 四维硬预算与安全校验

| 配置项（`AttachmentLimits`） | 默认值 | Spring / Solon 属性 |
| --- | --- | --- |
| `maxFileBytes` | `10 MiB`（`10,485,760`） | `ja.agent.attachments.max-file-bytes` |
| `maxRequestBytes` | `25 MiB`（`26,214,400`） | `ja.agent.attachments.max-request-bytes` |
| `maxAttachmentsPerMessage` | `8` | `ja.agent.attachments.max-attachments-per-message` |
| `maxAttachmentsPerRequest` | `16` | `ja.agent.attachments.max-attachments-per-request` |

实际生效上限取 `runtimeLimits.intersect(modelCapabilities.attachmentLimits())`；若完全禁用附件可传 `AttachmentLimits.none()`。

## 3. 附件持久化方式（内联 ACID / 本地 / 自定义 Blob SPI）

- **JDBC 5 表 WAL v2 模式**：会话 WAL 仅保存轻量元数据 `AttachmentRef`，二进制载荷默认以 ACID 事务直接内联存入 **`ja_session_attachment.payload_bytes`**（不创建隐藏的本地 `blobs/` 目录）；如宿主显式提供自定义非 `InMemoryAttachmentBlobStore` Bean（例如封装 OSS/MinIO/S3），则自动切换为外部存储并写入 `blob_ref`。
- **Local 模式**：由 `LocalStorageBundle` 内的 `LocalFileAttachmentBlobStore` 落盘到 `{dataDir}/blobs/`（64 位 SHA-256 哈希目录 + `.ja-meta/` 校验 sidecar）。
- **外部 URL 图片**：`ImageContent.url(...)` 完全绕过 `AttachmentBlobStore`，仅在 WAL 中保存校验后的 URL 引用。

一旦历史消息被 `COMPACTION` 节点压缩，旧附件自动退出 `effectiveHistory` 预检范围。详见 [存储与 Blob 扩展](/integrations/storage-and-blobs)。
