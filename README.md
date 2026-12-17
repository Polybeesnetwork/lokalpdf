# Privately

A privacy-first PDF utility suite built with Next.js App Router, React, TypeScript, Tailwind CSS, pdf-lib, PDF.js, JSZip, and Web Workers.

All document manipulation happens in the visitor's browser. PDFs, images, passwords, and generated files are never uploaded to Next.js, Vercel, or a database. The `/api/health` route reports application health only and does not require PostgreSQL.

## Tools

- Merge PDFs with file-level and page-level ordering
- Split by visual selection or page ranges; export individual pages as a ZIP
- Rotate, duplicate, delete, and reorder pages with undo/redo
- Convert PDF pages to high-DPI PNG or JPG images
- Convert JPG, PNG, and WebP images to A4, Letter, or Fit-to-Image PDFs
- Compress with Light, Balanced, or Extreme presets and exact size comparisons
- Add text watermarks and page numbers; strip common metadata
- Protect with real AES-256 encryption and reader permissions
- Unlock PDFs using an existing valid password

## Run locally

Requirements: Node.js 22 or newer and npm.

```bash
npm install
npm run dev
```

Open `http://localhost:3000`. No `.env` file, database, API key, or account is needed.

For a production check:

```bash
npx next typegen
npm exec tsc -- --noEmit --pretty false
npm run build
npm run start
```

## Deploy to Vercel

1. Push the repository to GitHub, including `package.json`, `vercel.json`, `src/`, `next.config.ts`, `tsconfig.json`, `postcss.config.mjs`, and `eslint.config.mjs`.
2. In Vercel, choose **Add New → Project** and import the GitHub repository.
3. Keep the **Next.js** framework preset. The included `vercel.json` uses `npm run build`.
4. Leave **Output Directory** empty/automatic. Do not enable static export; Vercel manages Next.js output automatically.
5. In **Settings → Build and Deployment → Node.js Version**, select **22.x or newer** if the project has an older saved setting.
6. No environment variables are required. In particular, do not add the sandbox's local `DATABASE_URL`; `127.0.0.1` is not a hosted database and the application does not need one.
7. Deploy, then open `/api/health`. It should return JSON containing `"ok": true` and `"database": "not-required"`.

If an earlier deployment failed, use **Redeploy → Clear build cache and redeploy** after updating the repository. This removes cached dependencies and build output from the previous configuration.

### GitHub Desktop or manual upload

The included `.gitignore` excludes `.env`, `.next`, `node_modules`, logs, and `.vercel`. Do not upload those folders or local environment files. If `.env` was committed previously, remove it from Git history or rotate any real credentials it contained; the included local PostgreSQL URL is only a sandbox value.

## Browser requirements

Use a current version of Chrome, Edge, Firefox, or Safari. PDF editing uses Web Workers and browser cryptography. PDF-to-image and raster compression also require `OffscreenCanvas`; high-DPI jobs can require substantial device memory. Processing limits depend on the visitor's device, not Vercel function limits.

## Privacy and storage

- Source bytes are passed to local workers with transferable ArrayBuffers.
- Resumable workspaces are stored in the browser's IndexedDB.
- Non-sensitive tool preferences are stored in localStorage.
- Password fields are explicitly blanked before preferences are persisted.
- **Start over** clears the active workspace; original files are never modified.
- No analytics, upload endpoint, server-side output directory, or remote download service is used.

## Compression behavior

Light rebuilds PDF objects and streams losslessly, but already optimized files may not become smaller. Balanced and Extreme rasterize pages to JPEG at 120 DPI and 80 DPI respectively; this can significantly reduce scans but removes selectable text and interactive page features. The interface always reports the actual before/after bytes, including when output is larger.
