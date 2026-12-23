# NexLearn Digital Products

A static, zero-budget-friendly digital products storefront built with **React**, **Vite**, **TypeScript**, **React Router (HashRouter)**, **Tailwind CSS**, and **Lucide React**.

Designed to deploy directly to free **GitHub Pages** with no paid hosting, no backend, no API keys, and no external font or CDN dependencies.

---

## Local Development

This repository uses **Bun** with `bun.lock`.

```bash
bun install --frozen-lockfile
bun run dev
```

Build and type-check:

```bash
bun run lint
bun run build
```

---

## GitHub Pages Deployment (â‚¹0 Setup)

This project includes an official GitHub Actions workflow at `.github/workflows/deploy.yml` using `oven-sh/setup-bun`, `actions/configure-pages`, `actions/upload-pages-artifact`, and `actions/deploy-pages`.

### Option A: Repository-based deployment (e.g., `https://<username>.github.io/nexlearn/`)

1. Create a public GitHub repository (e.g., `nexlearn`) and push this project (including `bun.lock`) to the `main` branch.
2. Open **Settings â†’ Pages** in your GitHub repository.
3. Under **Build and deployment â†’ Source**, select **GitHub Actions**.
4. Push to `main` (or trigger **Actions â†’ Deploy to GitHub Pages â†’ Run workflow**).
5. `VITE_BASE_PATH` is automatically derived and trailing-slash normalized from `steps.pages.outputs.base_path` (e.g., `/nexlearn/`).

### Option B: Root user-site deployment (e.g., `https://<username>.github.io/`)

1. Name your repository `<username>.github.io`.
2. Push to `main` (including `bun.lock`) and select **GitHub Actions** as the Pages source.
3. The workflow detects the root base path automatically (`/`), and `HashRouter` ensures every route works on page refresh.

### Manual Base Path Override (local testing)

```bash
# Repository subpath build
VITE_BASE_PATH=/nexlearn/ bun run build

# Root build
VITE_BASE_PATH=/ bun run build
```

By default, `vite.config.ts` falls back to `./` so the `dist/` bundle resolves assets relatively even without setting `VITE_BASE_PATH`.

---

## Manual Configuration Before Launch

1. **Site URL & Contact Info** (`src/config/site.ts`):
   - Set `publicSiteUrl` to your real GitHub Pages URL (or custom domain later).
   - Replace `contactEmailPlaceholder` with a monitored email address.
   - Add real social URLs to `socialLinks` only when public accounts exist.
2. **SEO Files**:
   - Update `YOUR_PUBLIC_SITE_URL` in `public/robots.txt` and `public/sitemap.xml`.
3. **Free Resource Downloads** (`public/products/` + `src/data/products.ts`):
   - Place each real, finalized PDF inside `public/products/`.
   - Set `downloadFile`, `fileType`, and `fileSize` on the corresponding product record.
   - Until a real file exists, the site automatically displays **Coming Soon**.
4. **Paid Products & Checkout**:
   - Keep `status: 'Coming Soon'` and `isPurchasable: false` until product files and a verified payment/delivery platform are configured.
5. **Policy Review**:
   - Replace all `[INSERT ...]` placeholders on `/privacy-policy`, `/terms-and-conditions`, and `/refund-policy`, and have them reviewed by the responsible adult or business operator before accepting payments.

---

## Feature Status

### Functional Today (No Backend Required)
- Complete 12-route storefront using `HashRouter`
- Client-side search across title, category, description, and tags
- Category filtering and sorting (Featured, Price Lowâ€“High, Price Highâ€“Low, Alphabetical)
- Dedicated Free Resources library with automatic local-file existence check
- Persistent client-side shopping cart (`localStorage`) with quantity controls, subtotal in INR, empty state, and clear cart
- Client-side contact form validation (honestly labeled as not yet connected)
- Responsive desktop, tablet, and mobile navigation
- Original local SVG brand mark, hero illustration, and product covers
- Dynamic per-page titles, meta descriptions, Open Graph metadata, and canonical URL placeholders

### Requires an External Service / Real Files Before Launch
- Actual downloadable PDF/digital product files (`public/products/`)
- Payment processing and automated digital file delivery
- Live contact form submission endpoint (e.g., Formspree, Web3Forms, or backend mail service)
- Newsletter signup storage (if added later)
- Reviewed legal/policy details and real business contact information

