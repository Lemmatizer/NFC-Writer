# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.22] - 2026-12-13

### Changed
- **Primary Domain Migration & Domain Lock (`nfc.cnatc.net`)**: Migrated all active application domains, canonical links, OpenGraph tags, Schema.org `WebApplication` metadata, and automatic `www`-to-root redirects to `nfc.cnatc.net` / `www.nfc.cnatc.net` across `index.html`, `src/App.tsx`, `public/robots.txt`, and `public/sitemap.xml` (with `<lastmod>` timestamps updated to `2026-12-13`). Updated the synchronous domain lock in `src/App.tsx` to authorize `nfc.cnatc.net`, `www.nfc.cnatc.net`, and local/private non-public hosts per `LICENSE` Section 2, and synced per-route canonical/`og:url` metadata dynamically.
- **Templates, Form Defaults & QR Utilities (`src/data.ts`, `WriteView.tsx`, `ToolsView.tsx`)**: Updated all built-in templates, writer input defaults/placeholders, and QR code defaults to `nfc.cnatc.net` and `cnatc.net` (`info@cnatc.net`, `support@cnatc.net`, `https://nfc.cnatc.net/`, `https://instagram.com/nfc.cnatc.net`).
- **License, Legal & Documentation Alignment (`LICENSE`, `README.md`, `LegalView.tsx`, `AboutView.tsx`)**: Updated Authorized Domains, branding clauses, Terms of Service hosting references, README website/hosting sections, and footer/sidebar links to `nfc.cnatc.net` / `www.nfc.cnatc.net`.
- **Synchronized Release Footprint**: Synchronized version `1.1.22` across `package.json`, `package-lock.json`, `metadata.json`, `public/sw.js`, `README.md`, `CHANGELOG.md`, `src/App.tsx`, `src/components/HomeView.tsx`, and `src/components/AboutView.tsx`.

## [1.1.21] - 2026-11-29

### Fixed
- **QR Code Generation (`ToolsView.tsx`)**: Replaced synthetic canvas drawing with real, spec-compliant scannable QR code generation powered by the `qrcode` package, and corrected the NTAG213 inspector specs to 180 Bytes total / 144 Bytes usable.
- **Write Verification & Calendar Formatting (`WriteView.tsx`)**: Replaced the simulated verification delay with best-effort Web NFC read-back verification via `NDEFReader.scan()`, fixed `formatICalDate` to emit valid `YYYYMMDDTHHMMSSZ` timestamps, and normalized iCalendar timestamps back to `datetime-local` format when loading presets.
- **Template Save & Preset Fidelity (`WriteView.tsx`)**: Updated `handleSaveAsTemplate` and `loadPresetTemplate` to preserve and restore `textLang`, `textEncoding`, `wifiAuth`, `wifiCrypt`, `localType`/`localPayload`, and `externalType`/`externalPayload`.
- **Object URL Cleanup & Haptic Settings (`ReadView.tsx`, `WriteView.tsx`)**: Moved embedded image `URL.createObjectURL` handling into a `useEffect` hook with `URL.revokeObjectURL` cleanup on unmount/change, and guarded `navigator.vibrate()` behind the user's `vibrationFeedback` setting.
- **Dialog & Modal Ergonomics (`App.tsx`, `HistoryView.tsx`, `SettingsView.tsx`)**: Replaced blocking browser `alert()` and `confirm()` calls with in-app confirmation modals and toast notifications.
- **History Filtering & Browser Detection (`HistoryView.tsx`, `HomeView.tsx`, `CompatibilityBanner.tsx`, `data.ts`)**: Added `Format / Erase Operations` and `Lock Operations` filters to History, added Android Opera and Edge detection across Web NFC compatibility checks and `HomeView` status indicators, updated compatibility notices in `ToolsView`, `ReadView`, and `WriteView` to list Chrome, Edge, and Opera, and fixed UI copy typos in `ReadView.tsx` and `LegalView.tsx`.
- **Help, Documentation & Sitemap Consistency (`HelpView.tsx`, `DocumentationView.tsx`, `public/sitemap.xml`)**: Corrected `HelpView` NTAG213 specs to 180 bytes total / 144 bytes writable NDEF capacity, aligned Chrome/Edge/Opera compatibility notes, updated tag-locking docs in `README.md`, `HelpView`, and `DocumentationView` to match `WriteView`'s `makeReadOnly()` support, and updated all `sitemap.xml` `<lastmod>` timestamps to `2026-11-29`.

### Changed
- **Author Attribution & Repository Links**: Standardized author references to **Lemmatizer** with profile and repository links (`https://github.com/Lemmatizer` and `https://github.com/Lemmatizer/NFC-Writer`) across documentation, licensing, and UI views.
- **License & Terms Alignment (`LICENSE`, `LegalView.tsx`)**: Reformatted `LICENSE` cleanly to an 80-column layout, clarified local modification and non-public self-hosting permissions in Section 2, narrowed Section 3c branding restrictions, listed `www.nfc.cnatc.net` under Authorized Domains, added the repository URL to Section 4b, and aligned `LegalView.tsx` Terms of Service with local non-public usage.
- **README & PWA Manifest (`README.md`, `public/manifest.json`)**: Reformatted the top Official Website, Repository, and License header in `README.md` into a structured list, updated `README.md` to reflect 18 NDEF format types and tag operations alongside React 19, and updated `manifest.json` (`name: "NFC Writer"`, `start_url: "/"`).
- **Client-Only Cleanup (`package-lock.json`, `AboutView.tsx`)**: Regenerated `package-lock.json` to remove unused lockfile entries and updated `AboutView.tsx` wording to reflect a strictly 100% client-side architecture.
- **Synchronized Release Footprint**: Synchronized version `1.1.21` across `package.json`, `package-lock.json`, `metadata.json`, `public/sw.js`, `README.md`, `CHANGELOG.md`, `src/App.tsx`, `src/components/HomeView.tsx`, and `src/components/AboutView.tsx`.

## [1.1.20] - 2026-09-26

### Added
- **Canonical Root Domain Migration (`nfc.cnatc.net`)**: Transitioned primary canonical URL, robots.txt, sitemap, OpenGraph tags, Twitter cards, and Schema.org `WebApplication` structured data blocks from `www.nfc.cnatc.net` to root domain `nfc.cnatc.net`.
- **Automatic Client-Side Redirection**: Configured an immediate client-side redirect routing `www.nfc.cnatc.net` visitors to root domain `nfc.cnatc.net` across both `index.html` (pre-execution script) and `src/App.tsx` (application router initialization).
- **Dual Hash & Path Route Resolution**: Enhanced `src/App.tsx` routing engine to seamlessly resolve both clean pathnames (`/read`, `/write`, `/templates`, `/tools`, `/history`, `/settings`, `/help`, `/documentation`, `/about`, `/legal`) and traditional hash anchors.
- **Dynamic SEO Page Titles**: Configured dynamic document `<title>` updates corresponding to active application routes for enhanced search indexing.
- **Unified Browser Storage & Persistence**: Consolidated the application origin to `nfc.cnatc.net` so all preferences, accent color configurations, custom templates, scan histories, and offline PWA service worker caches remain unified and persistent without origin fragmentation.

### Fixed
- **Sitemap Compatibility**: Fixed sitemap readability errors by removing all URL fragment identifiers (`#`) from `public/sitemap.xml`, which are prohibited by the Sitemaps XML protocol.
- **Canonical Origin Alignment in Sitemap & Robots**: Realigned all 11 XML sitemap `<loc>` endpoints and `robots.txt` Sitemap directives to `https://nfc.cnatc.net/`, resolving domain mismatch warnings.
- **W3C Datetime Synchronization**: Bumped all sitemap `<lastmod>` timestamps to current release date (`2026-09-26`).

### Changed
- **README Presentation & Harmonized License Notice**: Redesigned documentation presentation for improved reader flow and professional tone. Softened the license and hosting restriction notice into an integrated advisory note while retaining all legal bounds regarding authorized domains, forking, and attribution.
- **Synchronized Release Footprint**: Version set to `1.1.20` across `package.json`, `public/sw.js`, `README.md`, `CHANGELOG.md`, `src/App.tsx`, `src/components/HomeView.tsx`, and `src/components/AboutView.tsx`.

## [1.1.19] - 2026-08-22

### Added
- **Custom Color Picker**: Added a color input selector (`<input type="color">`) and custom hex text field in SettingsView allowing custom accent colors across the suite.
- **Dynamic CSS Variable Engine**: Implemented hex-to-RGB conversion setting CSS custom variables (`--accent-color`, `--accent-rgb`, `--color-primary-500`, etc.) dynamically on `:root` to update scrollbars, scanner glow effects, buttons, and active indicators.
- **Interface Motion Control**: Added support for `.no-animations` utility class hooked to `settings.animationEnabled` to toggle UI transitions and micro-animations.
- **Auto-Verify Writes Synchronization**: Connected `settings.autoVerifyWrites` directly to WriteView state to automatically sync verification preferences.

### Fixed
- **Preset Color Swatch Isolation**: Fixed a bug where customizing accent colors mutated preset color swatches (e.g. Option 2 Dynamic Blue) by isolating preset swatch styling from global CSS variable overrides.

### Changed
- **Enhanced Light Theme**: Upgraded Light Theme CSS overrides in `src/index.css` with clean light background panels, light input fields, and dark slate typography.
- **System Theme Listener**: Added automatic OS media query listener (`prefers-color-scheme`) when Theme is set to System Mode.
- **Synchronized Release Footprint**: Version bumped to `1.1.19` across `package.json`, `public/sw.js`, `README.md`, `CHANGELOG.md`, `src/App.tsx`, `src/components/HomeView.tsx`, and `src/components/AboutView.tsx`.

## [1.1.18] - 2026-08-22

### Added
- **Core Reading Engine**: Native W3C Web NFC scanner to poll, extract, and format high-frequency RFID/NFC sectors.
- **Dynamic Parsers**: Customized decoding visualizers for plain text, links, business vCards, Wi-Fi networks, maps coordinates, and raw hex representations.
- **Core Writing Engine**: Modular interfaces to configure, packetize, and program 12 separate NDEF record types onto tags with automated write-verification checksum checks.
- **NDEF Templates**: 20 precompiled built-in write profiles and custom profile exporters/importers using JSON configurations.
- **Hardware Diagnostics & Compatibility Matrix**: Real-time diagnostic checklist and device environment analyzer (screens, browsers, secure origin checks).
- **History Log Streams**: Sandboxed LocalStorage caches tracking scanned/written transactions with CSV/JSON exporters.
- **Web Utilities**: Dynamic client-side QR Code compiler canvas, Base64 codecs, and JSON validator beautifiers.
- **Progressive Web App (PWA)**: Custom `manifest.json`, registered cache-first `/sw.js` Service Worker, responsive vector shortcuts, and offline-first PWA caching.
- **Proprietary & Domain-Restricted License**: Source-available and domain-restricted legal framework under author Lemmatizer.
- **WPA3 & Binary WPS Wi-Fi Payloads**: WPS TLV big-endian binary compilation for native tap-to-connect prompts on Android devices and WPA3 Personal (SAE) security support.

### Changed
- **Pure Client-Side Architecture**: Consolidated zero server data, zero backend database dependencies, zero API keys, and 100% browser-local NFC execution.
- **Original Theme & Visual Aesthetics**: Preserved dark slate glassmorphism theme with adaptive accent engine and responsive light mode support.
- **Authorized Dual Domain Security**: Enforced strict domain restriction authorizing exclusively `nfc.cnatc.net` and `www.nfc.cnatc.net`.
- **Synchronized Release Footprint**: Consolidated version footprint to `1.1.18` across `package.json`, service worker cache declarations, app components, README, and system documentation.

## [1.1.17] - 2026-07-29

### Changed
- **Collapsible Changelog Interface**: Formatted system changelog history to display only the latest version by default with an interactive toggle dropdown to reveal older versions.
- **Unified Typographic Color Scheme**: Standardized all release headings, tag badges, and list entries to use a single cohesive color palette.
- **Synchronized Release Footprint**: Consolidated version footprint across all components, service worker caches, and documentation.

## [1.1.16] - 2026-07-22

### Changed
- **Authorized Dual Domain & Link Styling**: Expanded the domain restrictions to authorize strictly `nfc.cnatc.net` and `www.nfc.cnatc.net` with active, interactive clickable hyperlinks.
- **Complete Sitemap & Route Indexing**: Updated `sitemap.xml` with all client-side hash routes (`#about`, `#legal`, `#documentation`) and synchronized timestamps.
- **Pure Client-Side Architecture**: Removed unused packages to ensure a 100% client-side browser-only application architecture.

## [1.1.15] - 2026-07-14

### Changed
- **Metadata Optimization**: Removed inactive properties from `metadata.json` to keep application configuration aligned with zero-backend architecture.

### Fixed
- **Native Android Wi-Fi Connection Trigger**: Implemented full WPS (Wi-Fi Protected Setup) TLV big-endian binary compilation for native Android tap-to-connect prompts.
- **Cross-Device Wi-Fi Compatibility**: Designed a dual-record sequence compiling native binary WPS record followed by standard text `WIFI:` URI record.
- **CRLF Alignment for vCard & iCalendar**: Corrected line break formatting for vCard contacts and iCalendar schedules to standard network `\r\n` (CRLF).

## [1.1.14] - 2026-07-14

### Added
- **Proprietary & Domain-Restricted License**: Created custom `LICENSE` file under author's official GitHub username **Lemmatizer**.

### Changed
- **Attribution Brand Update**: Replaced all occurrences of author's real name with official GitHub username **Lemmatizer** across all app modules.

## [1.1.13] - 2026-07-14

### Changed
- **Absolute Domain Lock Enforcement**: Completely locked application execution exclusively to official domain hosts.

## [1.1.12] - 2026-07-14

### Added
- **Client-Side Domain Lock**: Implemented client-side domain lock enforcement preventing unauthorized domain hosting.

## [1.1.11] - 2026-07-07

### Fixed
- **Web NFC Scanner/Writer Cleanup**: Resolved critical race condition where fast state changes prematurely aborted the active `AbortController`.
- **Reference Resolution**: Instantiated `NDEFReader` object directly from `window.NDEFReader` to prevent sandboxed iframe reference errors.

## [1.1.10] - 2026-07-07

### Added
- **Interactive Dashboard Fixes**: Wired up all interactive buttons across tools, settings, and dashboard terminals.
- **WPA3 Personal (SAE) Support**: Added native support for WPA3 Personal (SAE) and WPA2/WPA3 Mixed security profiles.

## [1.1.3] - 2026-07-05

### Added
- **Preset Template Sync**: Enabled loading built-in or custom templates directly from the Templates screen into the Write screen's input fields.

## [1.1.2] - 2026-07-04

### Changed
- **Memory Format Options**: Added custom memory capacity input field to NDEF formatting options.

## [1.0.0] - 2026-07-04

### Added
- **Core Reading Engine**: Native scanner to poll, extract, and format high-frequency RFID/NFC sectors.
- **Dynamic Parsers**: Customized decoding visualizers for plain text, links, business vCards, Wi-Fi networks, maps coordinates, and raw hex representations.
- **Core Writing Engine**: Modular interfaces to configure, packetize, and program 12 separate NDEF record types.
- **NDEF Templates**: 20 precompiled built-in write profiles and custom profile exporters/importers.
- **Progressive Web App**: Custom `manifest.json`, registered cache-first Service Worker, and offline PWA support.
