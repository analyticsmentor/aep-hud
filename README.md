<div align="center">
  <img src="./icons/icon128.png" width="96" height="96" alt="AEP HUD Logo" />
  <h1>AEP HUD</h1>
  <p><strong>A lightweight, zero-tracking heads-up display for Adobe Experience Platform power users.</strong></p>
  <p>Switch across <strong>Organizations</strong>, <strong>Sandboxes</strong>, <strong>Solutions</strong>, and deep <strong>feature pages</strong> in <strong>one click</strong> — directly inside <code>experience.adobe.com</code>.</p>

  <p>
    <img src="https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?style=flat-square&logo=googlechrome&logoColor=white" alt="Chrome Manifest V3" />
    <img src="https://img.shields.io/badge/Tracking-Zero%20Analytics-16a34a?style=flat-square" alt="Zero Analytics" />
    <img src="https://img.shields.io/badge/Storage-100%25%20Local-0ea5e9?style=flat-square" alt="100% Local Storage" />
    <img src="https://img.shields.io/badge/Solutions-RTCDP%20%C2%B7%20AJO%20%C2%B7%20CJA%20%C2%B7%20Data%20Collection-ef2330?style=flat-square" alt="AEP Solutions" />
  </p>

  <p>
    Made by <a href="https://www.linkedin.com/in/rajd33p/" target="_blank" rel="noopener noreferrer"><strong>@raj</strong></a>
    &nbsp;·&nbsp;
    <a href="./PRIVACY.md"><strong>Privacy Policy</strong></a>
    &nbsp;·&nbsp;
    <a href="https://github.com/analyticsmentor/aep-hud/issues"><strong>Report Issue / Feature Request</strong></a>
  </p>

  <p>
    <a href="https://buymeacoffee.com/rajdsingh" target="_blank" rel="noopener noreferrer">
      <img height="36" src="https://bmc-cdn.nyc3.digitaloceanspaces.com/BMC-button-images/custom_images/orange_img.png" alt="Buy Me a Coffee" />
    </a>
  </p>
</div>

---

> [!IMPORTANT]
> **Zero-Tracking Privacy Guarantee:** AEP HUD collects **zero analytics**, stores **zero tokens or API keys**, runs **zero third-party scripts**, and operates **zero external servers**. Everything lives locally in your browser and communicates strictly with official Adobe endpoints. Read the full **[Privacy Policy](./PRIVACY.md)**.

---

## The Problem vs. The Solution

If you live inside Adobe Experience Platform — hopping across client orgs, dev/stage/prod sandboxes, and multiple Adobe solutions all day — you know how much time disappears into UI navigation and shell reloads.

| Daily AEP Workflow | Default AEP UI | With **AEP HUD** |
|---|---|---|
| Switch Org → Sandbox → Feature | 4–6 clicks + multiple full-shell reloads | **1 click** from the floating HUD |
| Jump across RTCDP, AJO, CJA, Data Collection | Open App Switcher → wait → expand nested left nav | **Direct deep links** grouped by solution |
| Compare two orgs or sandboxes side-by-side | Duplicate tab → manually re-switch org & sandbox | **`Cmd/Ctrl + Click`** any link to open in a background tab |
| Setup & credentials | Manual bookmarks that break across sandboxes | **1-click auto-discovery** using your active Adobe session |

---

## What It Covers

AEP HUD sits cleanly at the bottom of `experience.adobe.com` as a customizable frosted-glass dock and 3-column Workspace Switcher covering all four core AEP surfaces:

| Solution | Instant Deep-Link Access |
|---|---|
| **Data Collection** | Tags, Datastreams, Event Forwarding, Edge Extensions, Publishing Flows |
| **Customer Journey Analytics (CJA)** | Workspaces, Connections, Data Views, Components, Reports |
| **Real-Time CDP (RTCDP)** | Schemas, Datasets, Sources, Destinations, Profiles, Audiences, Queries |
| **Adobe Journey Optimizer (AJO)** | Journeys, Campaigns, Offers, Channels, Content Templates, Decisioning |

---

## Quick Start (30 Seconds)

1. **Install AEP HUD** from the Chrome Web Store.
2. **Sign in** to Adobe Experience Cloud at `https://experience.adobe.com/`.
3. **Click _Discover My Workspaces_** on the floating dock (or open **Settings → Sync Now**).
   - AEP HUD automatically discovers your entitled Adobe organizations, sandboxes, and product entitlements — **no API keys, no Developer Console project, no manual URLs**.
4. **Navigate in 1 Click:**
   - Click the **Org / Sandbox pill** to open the 3-column **Workspace Switcher**.
   - Click any **Solution pill** on the dock to jump straight into its feature links for the active org & sandbox.
   - Click the **AEP HUD logo** anytime to open the in-app **Guide & Privacy** panel.

---

## Power-User Controls

| Action | Shortcut / Gesture |
|---|---|
| **Open in background tab** | `Cmd + Click` (Mac) / `Ctrl + Click` (Win/Linux) or **Middle-Click** any solution or feature link |
| **Switch org / sandbox / feature** | Click the **Org / Sandbox pill** on the dock |
| **Dismiss overlay or popover** | Press `Esc` or click outside |
| **Move the floating dock** | Drag the left grip (`⋮⋮`) anywhere · **Double-click grip** to reset to bottom-center |
| **Resize the dock** | Drag left or right dock edge · **Double-click edge** to reset scale |
| **Resize Workspace Switcher** | Drag any edge or corner · **Double-click edge** to reset dimensions |
| **Declutter your view** | Open **Settings** (sliders icon) to pin/hide orgs, or hide unused sections & links |
| **Favorites & Recent Jumps** | Star frequently used pages or jump back from the dock's Favorites / Recents popover |
| **Light / Dark / System Theme** | Toggle anytime in **Settings** |
| **Minimize or Hide HUD** | Minimize to a compact corner pill, or click **Hide HUD** in Settings (click the **AEP HUD** toolbar icon anytime to relaunch) |

---

## Privacy & Security (Enterprise / InfoSec Ready)

AEP HUD is engineered so enterprise Adobe practitioners and InfoSec teams can trust it on day one:

- **Zero Tracking, Ever:** No analytics, no telemetry, no crash reporters, no cookies, no ads, and no third-party scripts.
- **Zero Credentials Stored:** Uses your active `experience.adobe.com` browser session strictly in ephemeral memory (RAM) during workspace sync. IMS access tokens, API keys, and passwords are **never** persisted to disk, logged, or sent off-device.
- **100% Local Storage:** Only org names/IDs, sandbox metadata, navigation links, favorites, and UI layout preferences are stored locally in `chrome.storage.local`. Erase everything in one click via **Settings → Clear All Data**.
- **Minimal, Adobe-Only Scope:** Runs strictly on `https://experience.adobe.com/*` and talks only to four official Adobe endpoints (`experience.adobe.com`, `ims-na1.adobelogin.com`, `exc-unifiedcontent.experience.adobe.net`, `platform.adobe.io`). No `<all_urls>`, `cookies`, `history`, or `webRequest` permissions.

See **[PRIVACY.md](./PRIVACY.md)** for the complete permission breakdown and Chrome Web Store Limited Use commitment.

---

## FAQ

<details>
<summary><strong>Does AEP HUD read or access my customer profiles, audiences, or analytics data?</strong></summary>
<br />
No. AEP HUD only reads workspace navigation metadata (org names/IDs, sandbox names/keys, product entitlements, and navigation menu URLs). It never queries, scrapes, or stores customer profiles, datasets, schema records, journeys, or reports.
</details>

<details>
<summary><strong>Why do I not need to configure an Adobe Developer Console API key?</strong></summary>
<br />
AEP HUD reuses your already-authenticated Adobe Experience Cloud browser session strictly in transient browser memory (RAM) while syncing your entitled orgs and sandboxes — nothing is saved or sent outside Adobe.
</details>

<details>
<summary><strong>How do I refresh links when Adobe adds new features or I get access to a new sandbox?</strong></summary>
<br />
Open <strong>Settings</strong> (sliders icon on the dock) and click <strong>Sync Now</strong>. AEP HUD also automatically learns updated navigation items as you browse AEP.
</details>

<details>
<summary><strong>Does AEP HUD run on non-Adobe websites?</strong></summary>
<br />
No. Its content scripts are strictly scoped to <code>https://experience.adobe.com/*</code> and remain completely inactive everywhere else.
</details>

<details>
<summary><strong>How do I hide the dock temporarily or delete all stored data?</strong></summary>
<br />
Open <strong>Settings → Hide HUD</strong> to hide it cleanly (click the Chrome toolbar icon anytime to relaunch). To wipe all local workspace data, click <strong>Settings → Clear All Data</strong> or uninstall the extension.
</details>

---

## Support & Feedback

- **Bug reports & feature ideas:** [Open an issue on GitHub](https://github.com/analyticsmentor/aep-hud/issues)
- **Contact:** `rajdeep91@outlook.com` · [LinkedIn (@raj)](https://www.linkedin.com/in/rajd33p/)

If **AEP HUD** saves you clicks and hours every week, consider supporting its continued maintenance:

<p>
  <a href="https://buymeacoffee.com/rajdsingh" target="_blank" rel="noopener noreferrer">
    <img height="36" src="https://bmc-cdn.nyc3.digitaloceanspaces.com/BMC-button-images/custom_images/orange_img.png" alt="Buy Me a Coffee" />
  </a>
</p>

---

## Disclaimer

AEP HUD is an independent community productivity tool. It is **not** affiliated with, sponsored by, or endorsed by Adobe Inc. Adobe, Adobe Experience Platform, Real-Time CDP, Adobe Journey Optimizer, Customer Journey Analytics, and Adobe Experience Cloud are trademarks of Adobe Inc.
