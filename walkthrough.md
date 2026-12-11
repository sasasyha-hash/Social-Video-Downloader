# Security Summary

Following a comprehensive system audit of the backend server, external media proxies, AI endpoints, request parsers, dependencies, and frontend workflows, the following security and reliability improvements were implemented:

1. **External URL & Network Boundary Validation (`server/urlSecurity.ts`, `server/downloader.ts`, `server/aiThumbnail.ts`)**
   - Added strict pre-flight validation on every remote URL processed by `/api/proxy-media`, `/api/stream`, `/api/download`, short-link expansion (`expandTikTokShortUrl`), and AI poster analysis (`fetchImageBase64`).
   - Enforces `http:`/`https:` schemes only, rejects embedded URL credentials (`user:pass@host`), blocks loopback/metadata/private/link-local hostnames and IP ranges (both IPv4 and IPv6/IPv4-mapped IPv6), and verifies DNS resolution records prior to outbound connections to block DNS-rebinding attacks.
   - Restricted outbound `curl` transfers with `--proto =http,https` and `--proto-redir =http,https` plus bounded redirect counts (`--max-redirs 4` / `5`) and stream cleanups on both request and response close.

2. **Request Size Limits, Bounded Caches & Argument Allowlisting (`server/downloader.ts`, `server/translation.ts`, `server/aiThumbnail.ts`, `server.ts`)**
   - Replaced unbounded JSON body accumulation across all POST API routes with `readJsonBodyWithLimit` (64 KB–256 KB caps, returning HTTP `413` if exceeded) and capped `/api/batch-resolve` to at most 200 URLs per batch.
   - Clamped HTTP byte-range calculations via `clampByteRange` (returning `416 Range Not Satisfiable` for out-of-bounds or inverted ranges, eliminating negative `Content-Length` headers).
   - Restricted audio bitrate, download format, and quality parameters passed to `ffmpeg` and cache filenames to strict allowlists (`64k`–`320k`, `mp4`/`mp3`/`jpg`/`jpeg`/`png`/`webp`, `4k`/`1080p`/`720p`/`480p`), and enforced a 10 MB byte cap on downloaded AI poster images plus a 1,000-character limit on translation text.
   - Bounded in-memory caches (`videoResolutionCache` at 250 entries, `dramaDetailCache` at 150 entries) with oldest-entry eviction.
   - Disabled `X-Powered-By`, added `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `X-Permitted-Cross-Domain-Policies: none` response headers, and sanitized unexpected 500 error outputs.

3. **AI Model Alignment & Frontend Reliability Fixes (`server/aiThumbnail.ts`, `server/translation.ts`, `src/components/AutoCycleWorkflowController.tsx`, `src/utils/notificationHelper.ts`, `src/components/BatchQueueScheduler.tsx`, `src/components/ImageGalleryViewer.tsx`, `src/components/YouTubeWatchModal.tsx`, `src/components/ShortDramaConverter.tsx`, `src/components/BatchDownloader.tsx`)**
   - Upgraded `@google/genai` and `express` packages, updated Gemini endpoints to active `gemini-4-hydrogen` and `gemini-3.5-flash-lite` models using `systemInstruction`, removed unsupported `temperature` / `maxOutputTokens` parameters on Gemini 4 requests, and validated hex palette values returned to the UI.
   - Resolved stale closures in the 6-step Auto-Cycle workflow controller (`isRunningRef`, `stepIntervalRef`, `completedCyclesRef`), closed temporary Web `AudioContext` instances after notification/scheduler chimes, fixed event-listener cleanup in `stopTabTitleAlert`, deferred ZIP object URL revocation so downloads complete cleanly, improved keyboard/accessibility support in `YouTubeWatchModal`, and eliminated horizontal mobile overflow (`390px`) in both the Short Dramas and Batch Queue workspaces.

## PoC Verification

### 1. External URL Boundary Checks (Blocked Local & Metadata Targets)
- **Attack Vector Tested**: Requesting cloud metadata or local server endpoints through the media proxy and stream routes:
  - `GET /api/proxy-media?url=http://169.254.169.254/latest/meta-data/`
  - `GET /api/proxy-media?url=http://127.0.0.1:3000/api/health`
  - Unit tests covering `file:///etc/passwd`, `gopher://127.0.0.1:6379/`, `http://[::1]:3000/`, `http://[::ffff:127.0.0.1]/`, `http://2130706433/`, `http://metadata.google.internal/`, and simulated DNS rebinding to `169.254.169.254` and `10.0.0.5`.
- **Verified Result**: All internal/private/metadata targets are rejected prior to spawning `curl` or opening sockets, returning HTTP `403` (`Access to private or reserved IP ranges is prohibited`), while valid CDN hosts remain accessible.

### 2. Byte-Range Boundary & Argument Allowlisting
- **Attack Vector Tested**: Out-of-bounds or inverted `Range` headers (`bytes=1500-2000`, `bytes=500-100`) and injected `bitrate` / `quality` / `format` parameters (`999k -i /etc/passwd`, `../../etc`, `exe`).
- **Verified Result**: `clampByteRange` rejects invalid bounds and triggers HTTP `416` responses; `sanitizeAudioBitrate`, `sanitizeDownloadFormat`, and `sanitizeQualityOption` normalize invalid values to safe defaults (`320k`, `mp4`, `1080p`).

### 3. Unit Tests, Build, Lint & Browser Verification
- Automated Node unit tests (`npx --yes tsx --test server/urlSecurity.test.ts src/utils/layoutHelper.test.ts`) verify URL boundary checks, range math, allowlists, bounded caches, and layout helpers.
- Build and TypeScript/ESLint verification (`compile_applet` and `lint_applet`) confirm zero compilation or static analysis errors, followed by live desktop (`1440x900`) and mobile (`390x844`) Playwright verification against the running application.
