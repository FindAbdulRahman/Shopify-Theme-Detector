# Changelog

All notable public updates and improvements to the **[StoreGains Shopify Theme Detector](https://storegains.com/merchant-tool/shopify-theme-detector/)** are documented in this file.

---

## [3.0.0] — 2026-12-12

### Added
- **Dual-Mode Tactile UI System:** Redesigned interface supporting crisp light and dark mode surfaces, high-contrast semantic badges, and refined monospace data pills (`JetBrains Mono`).
- **Smart Deep-Link Normalization:** Pasting a product (`/products/...`) or collection (`/collections/...`) URL now automatically normalizes to the store's root homepage for cleaner, more accurate store metadata extraction.
- **Expanded Shopify Storefront Verification:** Added fallback detection across modern `/cdn/shop/` asset paths and Shopify response headers for customized storefronts.
- **Title Fallback for Store Metadata:** Automatically falls back to `<title>` parsing when a store omits OpenGraph `og:site_name` tags.
- **Full Keyboard & Reduced-Motion Accessibility:** Added visible keyboard focus rings across all interactive chips and copy buttons, plus `prefers-reduced-motion` support for skeleton loaders.

### Improved
- **Order-Agnostic Meta Tag Parser:** Accurately extracts store names and SEO descriptions regardless of HTML attribute ordering or minification.
- **Race-Safe Instant Search Switching:** Rapidly clicking between demo store chips (`colourpop.com`, `gymshark.com`, `allbirds.com`) cleanly cancels in-flight requests without UI flicker.
- **Universal One-Click Copy:** Added clipboard fallback support so copying Theme Names, `.myshopify.com` domains, and Shop IDs works reliably across all desktop and mobile browsers.
- **Instant Cache Performance:** Improved caching reliability for popular queried brands, returning repeat lookups in under 200ms.

---

## [2.0.0] — 2026-11-21

### Added
- **Spotlight Hero Result Card:** Prominent top card displaying the detected Shopify theme name, version pill, **Official Shopify Theme** vs. **Custom / 3rd Party Theme** badge, and a one-click **Copy Name** action.
- **One-Click Demo Store Chips:** Instant testing chips for `colourpop.com`, `gymshark.com`, and `allbirds.com`.
- **Shimmer Skeleton Loader:** Responsive skeleton loading grid matching the live results layout.
- **One-Click Backend Copy Actions:** Dedicated copy buttons with `"Copied!"` confirmation states for `Myshopify Domain` and numeric `Shop ID`.

### Improved
- **Faster & Safer Extraction Engine:** Hardened URL validation, automatic `https://` prefixing, 20-second request timeout protection, and 12-hour smart result caching.
- **Mobile-First Responsive Layout:** Full single-column adaptive layout for smartphones under `640px`.

---

## [1.0.0] — Initial Public Release

### Added
- Core Shopify Theme Detector web tool launched at **[storegains.com/merchant-tool/shopify-theme-detector/](https://storegains.com/merchant-tool/shopify-theme-detector/)**.
- Real-time extraction for Shopify theme name, custom renamed title, schema version, theme role, Theme Store ID, `.myshopify.com` domain, Shop ID, primary currency, country target, and OpenGraph store metadata.
