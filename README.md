<div align="center">

<img src="assets/logo.png" alt="GMB Hunter PRO Logo" width="92" />

# GMB Hunter PRO (`v2.6.9`)

**Autonomous B2B Lead Radar, Contact Enrichment, Digital Audit & Multichannel Outreach Suite for Windows**

[![Latest Release](https://img.shields.io/badge/Latest%20Release-v2.6.9-4338ca?style=for-the-badge)](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/tag/v2.6.9)
[![Total Downloads](https://img.shields.io/github/downloads/ErIMRANALAM/GMB-Hunter-PRO-Releases/total?style=for-the-badge&color=0d9488&label=Downloads&v=2.6.9)](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(64--bit)-10143b?style=for-the-badge&logo=windows)](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/tag/v2.6.9)
[![Verified](https://img.shields.io/badge/Updates-SHA--256%20Verified-16a34a?style=for-the-badge)](#release-integrity--auto-updates)

[**Download v2.6.9 Installer (`Setup_GMB_Hunter_PRO_v2.6.9.exe`)**](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/download/v2.6.9/Setup_GMB_Hunter_PRO_v2.6.9.exe) &nbsp;•&nbsp; [Release Notes (`v2.6.9`)](#whats-new-in-v269) &nbsp;•&nbsp; [Feature Tour](#visual-product-tour) &nbsp;•&nbsp; [Quick Install](#quick-install-on-windows) &nbsp;•&nbsp; [FAQ](#frequently-asked-questions)

<br />

<img src="assets/screenshots/01-lead-radar-hero.png" alt="GMB Hunter PRO — Lead Radar Dashboard" width="100%" />

</div>

---

## Built for Agencies, Growth Teams & Local Lead Generators

**GMB Hunter PRO** turns Google Maps searches into enriched, qualified B2B pipelines without juggling browser extensions, separate email scrapers, spreadsheets, or external CRMs. Install once via the Windows Setup wizard, extract leads across one or dozens of cities in sequence, inspect digital deficits, generate localized outreach pitches, and manage deals through a unified desktop workspace.

> **Binary-Only Public Distribution**: Application source code is maintained privately in `ErIMRANALAM/GMB-Hunter-PRO`. This repository hosts **official compiled Windows Setup installers (`Setup_GMB_Hunter_PRO_v2.6.9.exe`), SHA-256 checksums, and `latest.json` update manifests** for one-click installation and verified in-app auto-updates.

<a id="whats-new-in-v269"></a>
## Latest Release: `v2.6.9` (Current)

| Artifact | Details |
| :--- | :--- |
| **Windows Setup Wizard** | [`Setup_GMB_Hunter_PRO_v2.6.9.exe`](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/download/v2.6.9/Setup_GMB_Hunter_PRO_v2.6.9.exe) (`43.3 MiB` / `45,443,368` bytes) |
| **SHA-256 Digest** | `e86c780bbe0b6fe425eef819147a517c58fe72436bcac99d2289a1ac9aca84f3` ([`.sha256`](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/download/v2.6.9/Setup_GMB_Hunter_PRO_v2.6.9.exe.sha256)) |
| **Update Manifest** | [`latest.json`](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/download/v2.6.9/latest.json) |

**Highlights in `v2.6.9`**:
- **Security & Settings Hardening**: Masked `auth_pass` on `GET`/`POST /api/proxy/config` (resolving masked bullets in `/api/proxy/test`), allowlisted proxy config keys and direct `WhatsAppOutreachProvider.save_config()` writes, stripped stale `has_*` flags, and standardized `request.get_json(silent=True) or {}` across all routes.
- **WhatsApp, Dedup & MySQL Parity**: Preserved prior live-verified `valid`/`invalid` WhatsApp statuses on offline checks; synced MySQL `outreach_logs` / `whatsapp_messages` reassignment and campaign counters during dedup merges; prevented `uniq_leads_source` lookup collisions (`ORDER BY (source_id = %s) DESC, id ASC`), cleared `deal_notes` on `full_row=True`, added legacy `whatsapp_messages.source_id` migration, and ensured every PyMySQL helper closes in `finally:`.
- **Audits, Updater & Build Guards**: Added `certifi` CA bundle support and accurate HTTP status/latency reporting on `HTTPError` (instead of `"Connection timeout"`), trimmed `agency_link` in audit reports, hardened manifest fallback asset-name validation, cleaned stale `dist/GMB_Hunter_PRO/` builds, guarded `--skip-build` against stale installers, and bumped `app.js?v=3.2.2`.

---

## Core Capabilities at a Glance

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎯 Lead Radar & Batch City Queue</h3>
      <p>Capture Google Maps listings with live streaming updates, target limits from 1 to 10,000, quick niche presets, and unattended multi-city / multi-keyword batch queues with pause, resume, and proxy shield rotation.</p>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ Deep Website & Review Enrichment</h3>
      <p>Automatically crawls business websites (homepage, <code>/contact</code>, <code>/about</code>) to harvest prioritized business emails (filtering out CDN asset strings), social handles, and optional 1–2★ customer complaints.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 CRM Kanban Pipeline & Deal Value</h3>
      <p>Switch seamlessly between Table View, drag-and-drop CRM Kanban columns, and Interactive Maps. Track outreach steps, deal values, currencies, and due follow-ups in one database.</p>
    </td>
    <td width="50%" valign="top">
      <h3>💬 WhatsApp Engine & Group Extractor</h3>
      <p>Validate mobile numbers vs. landlines before messaging. Dispatch via <b>WhatsApp Web (QR Pair)</b>, <b>1-Click Direct Chat</b>, <b>Meta Cloud API</b>, or <b>Gateway/Webhook</b> with pacing delays, Spintax, and group CSV/vCard export.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>✉️ SMTP Cold Email & AI Reply Copilot</h3>
      <p>Launch bulk personalized email sequences, scan IMAP replies, handle prospect objections across <b>English</b>, <b>Hindi</b>, and <b>Hinglish</b>, and schedule automated <b>Auto-Bump</b> follow-ups within business hours.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🩺 1-Click Digital Audit Scorecards</h3>
      <p>Generate 100-point Digital Health &amp; Google Business Profile audit cards checking HTTPS/SSL validity, server speed, mobile viewport, SEO meta tags, and conversion CTAs — exportable as branded HTML or client PDF.</p>
    </td>
  </tr>
</table>

---

<a id="visual-product-tour"></a>
## Visual Product Tour

### 1. Enriched Leads Table, Contact Hygiene & Complaint Signals
Filter harvested listings by email, phone, website presence, 4.5★+ ratings, or follow-up status. Run **Email Re-Hunter**, **Verify WA** (detecting active mobile lines vs. STD landlines), open conversation histories, or export clean **CSV (UTF-8 BOM)**, **TSV**, and **JSON** datasets.

<div align="center">
  <img src="assets/screenshots/02-leads-table-and-badges.png" alt="Enriched Leads Table with Email, WhatsApp, and Complaint Badges" width="96%" />
</div>

---

### 2. Visual CRM Pipeline & Deal Revenue Tracking
Track every prospect from initial extraction through **Step 1 / Step 2 / Step 3** touches, **Replied / Warm**, **Booked**, and **Won** deals with recurring or one-time revenue tracking, audit score pills, and due-date indicators.

<div align="center">
  <img src="assets/screenshots/03-crm-pipeline-kanban.png" alt="CRM Pipeline Kanban Board" width="96%" />
</div>

---

### 3. Smart Outreach Pitch Inspector & Multi-Market Framing
Generate context-aware pitches for **Cold Email**, **WhatsApp**, **Phone Script**, or **Social DM** in **India**, **USA**, or **UAE** tone framing and **English / Hindi / Hinglish** localization — then launch directly in your mail client or send via SMTP.

<div align="center">
  <img src="assets/screenshots/04-ai-pitch-drawer.png" alt="Smart Outreach Pitch Inspector Drawer" width="96%" />
</div>

---

### 4. Client-Ready 1-Page Website & GBP Audit Scorecard
Turn audit findings into high-converting sales assets. Each scorecard grades Google Maps trust signals, verified TLS/SSL encryption, server latency, mobile responsiveness, and on-page SEO out of 100 points and exports cleanly as printable HTML or PDF.

<div align="center">
  <img src="assets/screenshots/07-website-audit-scorecard.png" alt="1-Page Website & Google Business Profile Audit Scorecard" width="84%" />
</div>

---

### 5. Multi-Mode WhatsApp Outreach Engine & Anti-Ban Pacing
Pair your device once via persistent local session storage, configure micro-batch sizes, cooldown windows, human typing simulation, and E.164 country normalization, or switch to Meta Cloud API / Gateway Webhooks anytime.

<div align="center">
  <img src="assets/screenshots/05-whatsapp-outreach-engine.png" alt="WhatsApp Outreach Engine Configuration" width="96%" />
</div>

---

### 6. Interactive User Manual, Backup Vault & Database Sync
Every workspace ships with an offline, searchable **User Manual** (`?`), shortcut navigation (`/` filter focus, `Esc` modal/drawer close), smart cross-campaign deduplication, streaming SQLite backup/rollback snapshots, and optional 5-table MySQL mirroring (`tbl_campaigns`, `tbl_leads`, `tbl_settings`, `tbl_outreach_logs`, `tbl_whatsapp_messages`).

<div align="center">
  <img src="assets/screenshots/06-interactive-user-manual.png" alt="Interactive User Manual and Workflow Guide" width="96%" />
</div>

---

## Export, Sync & Automation Highlights

| Capability | Details |
| :--- | :--- |
| **Zero-Driver Browser Cascade** | Automatically uses installed **Google Chrome**, **Microsoft Edge**, or Playwright Chromium — no manual WebDriver downloads required. |
| **Offline-Ready UI** | Fonts, icons, and Leaflet map scripts are bundled locally (`100%` offline vendor assets). |
| **Formula-Safe Exports** | CSV (UTF-8 BOM), TSV, JSON custom field picker, WhatsApp group CSV/vCard (`.vcf`), and configurable direct-save folders. |
| **SQLite Safety Snapshots** | Online `conn.backup()` streaming snapshots plus automatic pre-restore rollback backups (`leads_safety_pre_restore_*.db`). |
| **Optional MySQL Mirroring** | Pure-Python `PyMySQL` sync into `utf8mb4` prefixed tables (`tbl_*`) whenever enabled in **Setting**. |
| **Proxy & IP Shield** | Supports single HTTP/SOCKS proxy or rotating proxy pool (`round_robin` / `random`) with credentials persisted locally. |

---

<a id="quick-install-on-windows"></a>
## Quick Install on Windows

### Step 1 — Download the `v2.6.9` Setup Wizard
1. Download [**`Setup_GMB_Hunter_PRO_v2.6.9.exe`**](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/download/v2.6.9/Setup_GMB_Hunter_PRO_v2.6.9.exe) directly (or open the [**Latest Release**](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/latest) page).
2. Optionally download **`Setup_GMB_Hunter_PRO_v2.6.9.exe.sha256`** to verify file integrity locally.

### Step 2 — Optional Checksum Verification (PowerShell)
```powershell
Get-FileHash .\Setup_GMB_Hunter_PRO_v2.6.9.exe -Algorithm SHA256
Get-Content .\Setup_GMB_Hunter_PRO_v2.6.9.exe.sha256
```
Confirm the hash matches `e86c780bbe0b6fe425eef819147a517c58fe72436bcac99d2289a1ac9aca84f3` before launching the installer.

### Step 3 — Run Setup & Launch
Run the downloaded installer wizard (`Setup_GMB_Hunter_PRO_v2.6.9.exe`), choose your destination folder, and launch **GMB Hunter PRO** from the Start Menu or Desktop shortcut.

### System Requirements

| Requirement | Specification |
| :--- | :--- |
| **Operating System** | Windows 10 or Windows 11 (64-bit) |
| **Browser Runtime** | Microsoft Edge or Google Chrome (pre-installed on Windows 10/11) |
| **Memory & Storage** | 4 GB RAM minimum (8 GB+ recommended for multi-city batch queues); ~250 MB free disk space |
| **Network** | Internet access for Google Maps scraping, website enrichment, SMTP/WhatsApp, and update checks |

---

<a id="release-integrity--auto-updates"></a>
## Release Integrity & In-App Auto-Updates

Every release published in this repository contains **three verified binary assets**:

- `Setup_GMB_Hunter_PRO_v<VERSION>.exe` — Standalone Inno Setup Windows installer
- `Setup_GMB_Hunter_PRO_v<VERSION>.exe.sha256` — Checksum file for local verification
- `latest.json` — Release metadata manifest (version, tag, asset filename, byte size, SHA-256 digest)

Inside **GMB Hunter PRO** (`Setting -> App Updates & Releases`), the built-in updater checks this public repository (with automatic fallback to `latest.json`), verifies the installer size, Windows `MZ` header, and SHA-256 checksum, gracefully closes running background sessions, and applies `/SILENT /CLOSEAPPLICATIONS` updates while keeping your `data/` database and WhatsApp session intact.

---

## Frequently Asked Questions

<details>
<summary><b>Will upgrading overwrite my leads database or saved settings?</b></summary>
<p>No. The Setup installer explicitly excludes runtime <code>data/</code> folders so your SQLite leads database (<code>leads.db</code>), backups, settings, and WhatsApp Web session remain preserved across upgrades.</p>
</details>

<details>
<summary><b>Do I need Python, Node.js, or Playwright drivers installed separately?</b></summary>
<p>No. The Setup installer bundles the Python runtime, Flask backend, and all dependencies. Browser automation automatically uses Google Chrome or Microsoft Edge already installed on Windows.</p>
</details>

<details>
<summary><b>Windows SmartScreen showed a publisher warning — is that expected?</b></summary>
<p>Yes, personal/indie installers without an EV code-signing certificate can trigger Windows SmartScreen initially. Verify the SHA-256 hash against the published <code>.sha256</code> file or <code>latest.json</code> before running <b>More info -> Run anyway</b>.</p>
</details>

<details>
<summary><b>Where is the application source code?</b></summary>
<p>Source code is maintained privately in <code>ErIMRANALAM/GMB-Hunter-PRO</code>. Only compiled Setup binaries, checksums, and release manifests are published here.</p>
</details>

---

<div align="center">

**[Download GMB Hunter PRO v2.6.9](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/download/v2.6.9/Setup_GMB_Hunter_PRO_v2.6.9.exe)** &nbsp;|&nbsp; **[Release Notes (`v2.6.9`)](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases/tag/v2.6.9)** &nbsp;|&nbsp; **[View All Versions](https://github.com/ErIMRANALAM/GMB-Hunter-PRO-Releases/releases)**

<sub>GMB Hunter PRO `v2.6.9` — Official Windows Installer Releases</sub>

</div>
