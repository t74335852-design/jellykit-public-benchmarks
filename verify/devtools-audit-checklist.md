# 60-Second Zero-Upload Verification Checklist (`jellykit.net`)

Live interactive guide and official CSP disclosure: **https://jellykit.net/verify/**

1. Open any tool on `https://jellykit.net/tools/` (for example `https://jellykit.net/tools/pdf-merge/` or `https://jellykit.net/tools/remove-metadata/`).
2. Open Chrome DevTools -> **Network** tab -> filter set to **All** (not only Fetch/XHR) -> enable **Preserve log** -> click **Clear**.
3. Create a synthetic canary file (e.g. a sample PDF or PNG with a unique filename like `canary-audit-2026.pdf`).
4. Optional strict test: switch Network throttling to **Offline** after the tool bundle finishes loading.
5. Drop the canary file into the tool, run the action, and export the output.
6. Confirm in DevTools Network (`All`):
   - **0 upload requests** carry your file bytes or canary filename to any remote host.
   - All downloaded outputs originate from local `blob:` URLs inside your browser memory.
   - Zero programmatic ad scripts (`adsbygoogle`, `doubleclick`, `googlesyndication`) exist in page HTML or the live `Content-Security-Policy` header.
