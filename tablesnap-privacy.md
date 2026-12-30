# Privacy Policy — TableSnap

**Last Updated:** December 30, 2026

TableSnap ("the Extension") is designed with a strict **100% local, offline-first** architecture. Your privacy is fundamental to how the Extension works.

## 1. Zero Data Collection

TableSnap does **not** collect, transmit, store remotely, sell, or share any personal data, browsing history, or web page content.

- All HTML table detection, ARIA grid parsing, point-and-click list extraction, data preview, and file generation (`.xlsx`, `.csv`, `.json`, and clipboard TSV) run **entirely locally inside your browser**.
- No web page data, extracted tables, URLs, or usage telemetry ever leave your device.
- TableSnap does **not** include any third-party analytics, tracking pixels, advertisements, or remote code execution.
- No account registration or sign-in is required.

## 2. Local Storage Usage

TableSnap uses Chrome's local extension storage (`chrome.storage.local`) strictly on your device to save:

- Your selected UI language preference (English or Simplified Chinese).
- Temporary snapshots of recently picked lists on the active page so they remain available when reopening the popup.

This data stays strictly on your local machine and is automatically removed if you uninstall the Extension or clear your browser's extension storage.

## 3. Permissions Explained

TableSnap requests only the minimal Chrome Manifest V3 permissions necessary for its single purpose:

- **`activeTab`**: Grants temporary access to the currently active tab strictly when you explicitly click the TableSnap toolbar icon, allowing the Extension to scan or pick tables on that page.
- **`scripting`**: Injects the on-demand content script into the active tab only after you interact with the Extension, enabling table detection, interactive element picking, and temporary visual highlighting without running persistently across all websites.
- **`storage`**: Persists your local UI preferences and temporary picked-list state in `chrome.storage.local`.
- **`sidePanel`**: Allows you to open TableSnap in Chrome's native Side Panel for a larger workspace alongside the current web page.
- **Optional site access (`optional_host_permissions`: `http://*/*`, `https://*/*`)**: Not requested on install. Requested strictly on-demand only if you click "Allow Side Panel & Scan Now" so the Side Panel can automatically scan tables as you switch tabs without clicking the toolbar icon every time.

TableSnap does **not** request mandatory `host_permissions`, `tabs`, `cookies`, `history`, `bookmarks`, or `webRequest`.

## 4. Third-Party Services

The v1.0 release of TableSnap makes **zero network requests** and communicates with no external servers or third-party services.

## 5. Changes to This Privacy Policy

If future versions introduce optional features that require network communication (for example, optional paid license key verification), this Privacy Policy will be updated transparently before any such release, and core local table extraction will remain offline.

## 6. Contact

If you have any questions about this Privacy Policy or how TableSnap handles data, please open an issue in the project repository or contact the developer via the support link listed on the TableSnap Chrome Web Store page.
