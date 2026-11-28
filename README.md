# ATLAS X+ v14 — Direct PDF + OCR + Mind Maps

## What is fixed
- Corrected the direct-PDF extension validation regular expression.
- Added a visible home-screen URL input and a gateway connection test button.
- Added a `/health` endpoint to the Cloudflare Worker so the site can show whether the Worker is reachable before attempting a textbook.
- Improved error messages to show HTTP status and Worker response details instead of a generic CORS message.
- Fixed ambient background stacking with an isolated body stacking context; animated orbs and grain should now render behind the Liquid Glass interface.
- Preserved the existing Liquid Glass design, study studio, OCR pipeline, lesson segmentation and mind-map components.

## Deploy website files
Upload all files in this folder to the root of the GitHub repository and replace the existing files. Keep `atlas-config.js` in the root.

## Cloudflare Worker
This package has `worker.js` and `wrangler.toml` in the root to avoid the previous root/subfolder confusion.
If the Worker is already deployed, update its source with this `worker.js` and redeploy. Keep the Production variable:
- `ALLOWED_ORIGIN` = `https://ukvvls.github.io`

The worker URL remains:
`https://atlas-v13.mohamedfawzy82009.workers.dev`

Check `atlas-config.js`:
```js
window.ATLAS_CONFIG = {
  API_BASE: "https://atlas-v13.mohamedfawzy82009.workers.dev"
};
```

## First test
1. Open the site in a private tab or hard-refresh.
2. On the home screen, press "اختبر الاتصال".
3. It should report a successful Cloudflare connection.
4. Then paste a direct PDF URL from `https://elearnningcontent.blob.core.windows.net/...` and start analysis.
5. Test with a short book or sample first; full scanned books can take time and memory on phones.

## Important architecture note
This uses a browser-side PDF.js + OCR workflow after the Worker streams the PDF. This is simpler to deploy and keeps the Worker focused on fetching official PDFs. It avoids introducing a separate orchestration platform such as n8n, which would add setup, credentials and another service without improving OCR quality for this single static-site workflow. For much larger books or background processing, the next architectural step would be Cloudflare Queues + R2 + a backend job status API, not a visual automation tool.

## Security and limits
- The Worker is a restricted Ministry-PDF gateway, not a general proxy.
- GitHub Pages cannot securely hide AI keys or provide server-enforced admin accounts.
- The Worker does not currently proxy AI calls or provide server-side admin authentication.
- OCR quality depends on scan clarity, page rotation, Arabic reading order, memory and device performance.
- Worker host allowlist currently includes only `elearnningcontent.blob.core.windows.net`.
