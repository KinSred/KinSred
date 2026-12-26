<p align="right">
  <strong>English</strong> &nbsp;|&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

<a href="https://tribao.site/en/" target="_blank" rel="noopener noreferrer">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Nguyễn Giang Tri Bảo — Founder & Product Engineer at EzManager" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</a>

<p align="center">
  <a href="https://tribao.site/en/"><strong>Portfolio</strong></a>
  &nbsp;·&nbsp;
  <a href="https://ezmanager.info.vn/"><strong>EzManager</strong></a>
  &nbsp;·&nbsp;
  <a href="https://ezresort.online"><strong>EZResort</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KinSred/ezpos-app"><strong>EzPOS</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KinSred/ez-recon"><strong>EzRecon</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/KinSred/ez-quant"><strong>EzQuant</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:tribao.dev@gmail.com"><strong>Email</strong></a>
</p>

---

I run **[EzManager](https://ezmanager.info.vn/)** and build operational tools for small hospitality businesses, retail counters, and back-office teams. I handle the full stack myself: talking to front-desk staff on site, designing the data model, coding web and desktop apps, wiring thermal printers and barcode scanners, and supporting live rollouts.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/blueprint-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/blueprint-light.svg" />
  <img alt="How EzManager systems fit together — EZResort, EzPOS, EzRecon, EzQuant" src="./assets/blueprint-dark.svg" width="100%" />
</picture>

---

### What I Build

| Product | Type | What it solves | Status | Link |
| :--- | :--- | :--- | :--- | :--- |
| **EZResort** | SaaS | Connects front desk, room timeline, restaurant POS, kitchen tickets, stock deduction, and agency receivables for resorts and homestays. | Running at **3 live properties** | [ezresort.online](https://ezresort.online) |
| **EzPOS** | Desktop (OSS) | Offline-first retail POS on Windows & macOS with multi-cart checkout, USB/phone barcode scanning, VietQR, customer debt, and 80mm ESC/POS receipts. | Packaged **`v1.0.5`** (`Win` / `macOS`) | [KinSred/ezpos-app](https://github.com/KinSred/ezpos-app) |
| **EzRecon** | Web (OSS) | Browser-local COD and shipping fee reconciliation for GHN, GHTK, ViettelPost, J&T, and SPX. Parses spreadsheets in a Web Worker; files never leave the device. | Live demo (`v1.2.0`) | [KinSred/ez-recon](https://github.com/KinSred/ez-recon) · [Demo](https://kinsred.github.io/ez-recon/) |
| **EzQuant** | Python / Web (OSS) | Binance Spot trading & backtesting workbench with `Decimal` risk caps, a kill switch, fail-closed AI review, and live execution locked off by default. | Paper mode & lab (`v1.2.0`) | [KinSred/ez-quant](https://github.com/KinSred/ez-quant) |
| **EzManager** | Web Hub | Main product site, official desktop downloads, and legal/privacy documentation for the suite. | Live | [ezmanager.info.vn](https://ezmanager.info.vn/) |

<details>
<summary><strong>Technical notes (EZResort, EzPOS, EzRecon, EzQuant)</strong></summary>

<br />

- **EZResort**: Remote resorts lose internet often, so reception cannot freeze every time Wi-Fi blinks. Room timelines and guest lists stay cached locally through Firestore offline persistence and sync once the connection returns. Data isolation (`tenantId`) and role checks live in Firestore Security Rules, never just on the client.
- **EzPOS**: Built on React 19, Electron, and IndexedDB (Dexie). Checkout, inventory deduction, debt updates, and loyalty points run inside a single IndexedDB transaction so partial writes cannot happen on a crash. Thermal receipts stream raw ESC/POS bytes directly to 80mm printers (USB or RFC 1918 LAN port `9100`) instead of going through slow OS print dialogs.
- **EzRecon**: Parses `.csv` and `.xlsx` carrier files up to 15 MB inside a Web Worker with `exceljs` and PapaParse, skipping Vietnamese carrier report banners automatically. Sessions and saved column mappings stay in IndexedDB, with 1-click dispute text drafts and multi-sheet Excel exports.
- **EzQuant**: Uses Python `Decimal` math across indicators (`EMA`, `RSI`, `ATR`), position sizing, and backtesting (`0.25%` per-trade risk cap, `1%` daily loss lock, `5%` drawdown kill switch). Roles are verified server-side, and static AST checks block live order endpoints unless explicitly enabled.

</details>

---

### How I Make Engineering Trade-offs

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><code>01</code> Never trust the client with tenant IDs</strong><br /><br />
      In multi-property SaaS, the browser never decides which tenant a write belongs to. Tenant boundaries and roles are enforced in Firestore Security Rules before data is written.
    </td>
    <td width="50%" valign="top">
      <strong><code>02</code> Plan for dead Wi-Fi, not ideal Wi-Fi</strong><br /><br />
      Unstable connections are normal at resorts and small shops. Room timelines stay cached locally via Firestore persistence, and counter checkout runs completely offline on IndexedDB.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><code>03</code> Hardware shapes the architecture</strong><br /><br />
      USB scanners, 80mm thermal printers, and aging shop PCs change how you write software: raw ESC/POS byte streams, isolated scanner key buffers, and one-click local JSON backups.
    </td>
    <td width="50%" valign="top">
      <strong><code>04</code> Sit at the counter before writing code</strong><br /><br />
      Most operational bugs come from guessing how staff work during rush hour. Watching cashiers and receptionists shows which keyboard shortcuts matter and which misclicks cost money.
    </td>
  </tr>
</table>

---

### Day-to-Day Stack

| Area | Tools I ship with |
| :--- | :--- |
| **Web & UI** | `TypeScript` · `React 19` · `Vite` · `Tailwind CSS` · `Web Workers` · `HTML5 Canvas` |
| **Desktop & Peripherals** | `Electron` · `Windows / macOS` · `ESC/POS Thermal Printing` · `HID Barcode Scanners` · `VietQR / SePay` |
| **Backend & Data** | `Firestore` · `Firebase Auth` · `Security Rules & RBAC` · `Python / FastAPI` · `PostgreSQL` |
| **Offline & Local Storage** | `IndexedDB` · `Dexie.js` · `Firestore Offline Cache` · `Atomic Local Transactions` · `JSON Backup / Restore` |

---

Open to Product Engineer roles and practical software projects.  
Reach me at **[tribao.site](https://tribao.site/en/)** · **[tribao.dev@gmail.com](mailto:tribao.dev@gmail.com)** · **[Zalo](https://zalo.me/0833745633)**
