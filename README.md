# AEP HUD

**A lightweight, zero-tracking heads-up display for Adobe Experience Platform power users.**

Switch across **Organizations**, **Sandboxes**, **Solutions** (Data Collection, Customer Journey Analytics, Real-Time CDP, Adobe Journey Optimizer), and deep **feature pages** in **one click** — directly from a sleek floating dock inside `experience.adobe.com`.

> **100% Local · Zero Tracking · Zero Analytics · Zero Credentials Stored**
> Read the full [Privacy Policy](./PRIVACY.md).

---

## The Problem

If you spend your day inside Adobe Experience Platform — especially across multiple client orgs, dev/stage/prod sandboxes, and solutions — you know the tax of the default UI:

1. Open the Org Switcher → pick an organization → wait for the Experience Cloud shell to reload.
2. Open the Sandbox Switcher → find the right sandbox → wait for another reload.
3. Open the App Switcher → jump to RTCDP, AJO, CJA, or Data Collection → wait again.
4. Expand nested left-navigation menus to reach Schemas, Datasets, Profiles, Segments, Tags, Datastreams, Journeys, or Workspaces.

Repeat that 30–50 times a day and you lose hours to pure navigation friction.

## The Solution

**AEP HUD** sits unobtrusively on `experience.adobe.com` as a customizable floating dock and instant workspace overlay:

- **1-Click Context Switching:** Select any Organization + Sandbox + Solution + Feature directly from a unified 3-column overlay — skipping intermediate reloads.
- **Automatic Workspace Discovery:** Click **Discover My Workspaces** once. AEP HUD reads your entitled Adobe organizations, sandboxes, and product entitlements using your active browser session — no manual URL copying, no API keys, no Developer Console project setup.
- **All 4 Core Solutions in One Place:**
  - **Data Collection** (Tags, Datastreams, Event Forwarding, Edge Extensions)
  - **Customer Journey Analytics (CJA)** (Workspaces, Connections, Data Views, Components)
  - **Real-Time CDP (RTCDP)** (Schemas, Datasets, Sources, Destinations, Profiles, Audiences, Queries)
  - **Adobe Journey Optimizer (AJO)** (Journeys, Campaigns, Offers, Channels, Content Templates)
- **Built for Speed:**
  - **`Cmd + Click`** (Mac) / **`Ctrl + Click`** (Windows/Linux) or **Middle-Click** any solution pill or feature link to open it in a new background tab while keeping your current view intact.
  - **Favorites & Recent Jumps** for one-click access to your most-used pages.
  - **Pin or Hide** noisy orgs, sandboxes, sections, or links so only what you actively work on stays visible.
  - **Drag & Resize Everything:** Reposition the dock anywhere (double-click the drag handle to reset), drag dock edges to scale, or resize the switcher overlay from any edge/corner.
  - **Light, Dark, and System Glass Themes** + one-click **Minimize to Corner Pill** or **Hide HUD** (click the Chrome toolbar icon anytime to relaunch).

---

## Quick Start

1. **Install AEP HUD** from the Chrome Web Store.
2. **Sign in to Adobe Experience Cloud** at `https://experience.adobe.com/`.
3. **Click _Discover My Workspaces_** on the floating dock (or open Settings → **Sync Now**).
4. **Navigate in 1 Click:**
   - Click the **Org / Sandbox pill** on the dock to open the full Workspace Switcher.
   - Click any **Solution pill** (Data Collection, CJA, RTCDP, AJO) to browse its deep feature links for the active org & sandbox.
   - Click the **AEP HUD logo** on the dock or overlay anytime to view the in-app Quick Guide & Privacy Guarantee.

---

## Power-User Tips

| Action | How |
|---|---|
| Open feature in a new tab | `Cmd/Ctrl + Click` or Middle-Click any solution pill or feature link |
| Open Workspace Switcher | Click the Org / Sandbox pill on the dock |
| Close open overlay/popover | Press `Esc` or click outside |
| Move the dock | Drag the left grip handle (`⋮⋮`); double-click the grip to reset to bottom-center |
| Resize the dock | Drag the left or right edge of the dock; double-click an edge to reset scale |
| Resize the Workspace Switcher | Drag any edge or corner; double-click an edge to reset dimensions |
| Declutter your workspace | Open **Settings** (sliders icon) to pin/hide orgs, or toggle visibility icons on sections/links |
| Hide & relaunch HUD | Click **Hide HUD** in Settings; click the **AEP HUD** icon in Chrome's toolbar to bring it back |

---

## Privacy & Security Architecture

AEP HUD was built for enterprise Adobe practitioners and InfoSec review:

- **Zero Analytics & Zero Tracking:** No telemetry, no crash reporters, no cookies, no third-party scripts, and no external servers owned or operated by the developer.
- **Zero Credentials Stored:** Uses your already-authenticated Adobe Experience Cloud browser session strictly in ephemeral memory (RAM) during workspace sync. Access tokens, API keys, and passwords are **never** saved to disk, logged, or transmitted outside Adobe.
- **100% Local Storage:** Only organization names/IDs, sandbox metadata, navigation links, favorites, and UI preferences are stored locally in `chrome.storage.local` on your machine. Wipe everything anytime via **Settings → Clear All Data**.
- **Strictly Scoped Permissions:** Runs exclusively on `https://experience.adobe.com/*` and communicates solely with official Adobe endpoints (`experience.adobe.com`, `exc-unifiedcontent.experience.adobe.net`, `ims-na1.adobelogin.com`, and `platform.adobe.io`).

For the full permission breakdown and data-handling commitments, see **[PRIVACY.md](./PRIVACY.md)**.

---

## Feedback & Issues

Found an AEP navigation link that changed, or have a workflow idea?
Open an issue in this repository: **[Report an Issue / Request a Feature](https://github.com/analyticsmentor/aep-hud/issues)**.

---

## Disclaimer

AEP HUD is an independent community productivity tool. It is **not** affiliated with, sponsored by, or endorsed by Adobe Inc. Adobe, Adobe Experience Platform, Real-Time CDP, Adobe Journey Optimizer, Customer Journey Analytics, and Adobe Experience Cloud are trademarks of Adobe Inc.
