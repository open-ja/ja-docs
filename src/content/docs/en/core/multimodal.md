---
title: Multimodal & Attachments
description: Native image (inline base64 and external HTTP/HTTPS URL), PDF, and text document inputs with SSRF-hardened URL validation, 4-dimensional budgets, and ACID inline / pluggable blob persistence.
---

<!-- @author kongweiguang -->

`ja-ai` and `ja-core` support **image, PDF, and text document** inputs natively, unifying MIME + magic-byte validation, byte/count budgets, tenant-isolated binary persistence, and post-compaction detachment.

## 1. Supported Content Blocks

| Content Block | Modality | Default Allowed MIME Types / Forms |
| --- | --- | --- |
| `new ImageContent(base64Data, mimeType)` / `ImageContent.base64(base64Data, mimeType)` | `IMAGE` | Inline base64: `image/png`, `image/jpeg`, `image/webp`, `image/gif` |
| `ImageContent.url(url)` / `ImageContent.url(url, mimeType)` | `IMAGE` | External HTTP(S) URL (optional MIME hint; mutually exclusive with base64) |
| `DocumentContent(base64Data, mimeType, fileName)` | `PDF` | `application/pdf` |
| `DocumentContent(base64Data, mimeType, fileName)` | `TEXT_DOCUMENT` | `text/plain`, `text/markdown`, `text/csv`, `application/json` |

```java
import io.github.kongweiguang.ja.ai.model.DocumentContent;
import io.github.kongweiguang.ja.ai.model.ImageContent;
import io.github.kongweiguang.ja.ai.model.TextContent;
import io.github.kongweiguang.ja.ai.model.UserMessage;
import java.util.List;

UserMessage multimodal = new UserMessage(List.of(
        TextContent.of("Check whether these receipt screenshots match the total on the PDF invoice."),
        ImageContent.base64(pngBase64, "image/png"),
        ImageContent.url("https://cdn.example.com/receipt.png", "image/png"),
        new DocumentContent(pdfBase64, "application/pdf", "invoice.pdf")));
session.prompt(multimodal);
```

### External Image URL Validation & Provider Matrix

`ImageContent.url(...)` **bypasses `AttachmentBlobStore` completely** (no byte fetch or blob upload). At construction time, **`ImageUrlValidator`** performs **syntactic, non-DNS-blocking SSRF validation**:

- Permits only `http` / `https` schemes (normalized to lowercase, max length `8192`) without whitespace or ISO control characters, and rejects invalid TCP ports outside `1..65535`;
- Rejects userinfo (`user:pass@`), `%`-encoded host sequences / zone IDs, `localhost`, and `*.localhost`;
- Rejects non-canonical numeric/shorthand IPv4 forms (decimal, hex, octal, or fewer than 4 octets) and blocks private, loopback, link-local / cloud metadata (`169.254.0.0/16`), CGNAT (`100.64.0.0/10`), multicast, and reserved/TEST-NET IPv4/IPv6 ranges, as well as IPv4-mapped (`::ffff:0:0/96`), IPv4-compatible (`::/96`), NAT64 (`64:ff9b::/96`, `64:ff9b:1::/48`), IPv4-translated (`::ffff:0:0:0/96`), 6to4 (`2002::/16`), Teredo (`2001:0000::/32`), and deprecated site-local (`fec0::/10`) IPv6 ranges;
- Redacts query/fragment tokens (and malformed userinfo) in `toString()`, summary transcripts, and SSE wire events, returning `<invalid-url>` in logs for unparseable or opaque inputs.

| Provider API | `ImageContent.url(...)` Mapping |
| --- | --- |
| OpenAI Chat Completions | `image_url.url` |
| OpenAI Responses | `input_image.image_url` |
| Anthropic Messages | `source.type = "url"` |
| Google Gemini | Fails fast with **`UNSUPPORTED_MEDIA` (`A0415`)** before any HTTP call |

:::tip[Practical Guidance: Attachments vs. Workspace / Business OSS + Tools]
- **Ordinary or large business files** (Excel sheets, large logs, long PDFs, source code) should live in the workspace or your business OSS with only a path or ID in the prompt, read on demand by tools;
- **`ImageContent.url(...)` or inline attachments** are intended for direct visual understanding or short documents sent straight to the model.
:::

## 2. Four-Dimensional Hard Budgets & Validation

| Setting (`AttachmentLimits`) | Default | Spring / Solon Property |
| --- | --- | --- |
| `maxFileBytes` | `10 MiB` (`10,485,760`) | `ja.agent.attachments.max-file-bytes` |
| `maxRequestBytes` | `25 MiB` (`26,214,400`) | `ja.agent.attachments.max-request-bytes` |
| `maxAttachmentsPerMessage` | `8` | `ja.agent.attachments.max-attachments-per-message` |
| `maxAttachmentsPerRequest` | `16` | `ja.agent.attachments.max-attachments-per-request` |

Effective limits are `runtimeLimits.intersect(modelCapabilities.attachmentLimits())`. Use `AttachmentLimits.none()` to disable attachments entirely.

## 3. Attachment Persistence (ACID Inline / Local / Custom Blob SPI)

- **JDBC 5-table WAL v2 mode**: session WAL entries store only lightweight `AttachmentRef` metadata, and binary payloads default to ACID inline **`ja_session_attachment.payload_bytes`** (no hidden local `blobs/` directory is created). Supplying a custom non-`InMemoryAttachmentBlobStore` bean (for OSS/MinIO/S3) automatically switches storage to `blob_ref`.
- **Local mode**: `LocalStorageBundle`'s `LocalFileAttachmentBlobStore` writes under `{dataDir}/blobs/` (single 64-char SHA-256 hash dir + `.ja-meta/` integrity sidecars).
- **External URL images**: `ImageContent.url(...)` bypasses `AttachmentBlobStore` entirely and stores only the validated URL reference.

Once historical messages are compacted by a `COMPACTION` entry, old attachments automatically drop out of `effectiveHistory` preflight checks. See [Storage & Blob Stores](/en/integrations/storage-and-blobs).
