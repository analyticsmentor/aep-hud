# Privacy Policy — AEP HUD

**Effective Date:** December 2026
**Extension Name:** AEP HUD (Chrome Manifest V3 Extension)

---

## The Short Version (Zero-Tracking Guarantee)

AEP HUD is built with a strict **privacy-first, 100% local** architecture:

- **We do not track you.** Zero analytics, zero telemetry, zero usage metrics, zero cookies, zero advertising SDKs, and zero third-party scripts.
- **We do not store credentials, tokens, or API keys.** AEP HUD never persists, logs, or exports your Adobe IMS access tokens, passwords, or API keys.
- **We do not operate any external backend or server.** Your data never leaves your browser except for direct, authenticated requests to official Adobe endpoints.
- **Everything stays on your device.** Your saved workspace index and UI preferences live solely inside Chrome's local extension storage (`chrome.storage.local`) and can be erased in one click.

---

## 1. Information AEP HUD Accesses (and How It Is Used)

When you are signed in to Adobe Experience Cloud (`https://experience.adobe.com/`) and trigger workspace discovery or browse AEP pages, AEP HUD accesses only the minimum metadata required to build your 1-click navigation menu:

1. **Active Adobe Browser Session (Ephemeral RAM Only):**
   - To list your entitled organizations, sandboxes, and product entitlements without requiring you to create API credentials, AEP HUD reads your active Adobe Experience Cloud session context directly from your open `experience.adobe.com` tab.
   - This session token is held **strictly in transient browser memory (RAM)** for the duration of the Adobe API call. It is **never** written to `chrome.storage`, `localStorage`, cookies, disk, console logs, or any non-Adobe destination.
2. **Workspace Navigation Metadata (Stored Locally Only):**
   - Organization display names, IMS org IDs, tenant slugs, and Adobe solution entitlements (Data Collection, CJA, RTCDP, AJO).
   - Sandbox names, keys, types (e.g., production / development), and default flags.
   - Navigation menu structure and page URLs on `experience.adobe.com` observed while you browse AEP.
   - Your personal HUD customization: pinned/hidden orgs, hidden links/sections, favorites, recent navigation jumps, theme choice, and dock/overlay layout coordinates.

AEP HUD **never** reads, scrapes, or stores customer profiles, audience records, schema payloads, datasets, journey content, analytics reports, or any business/PII data inside your Adobe sandboxes.

---

## 2. Data Storage & Deletion

- **Where data is stored:** Exclusively on your local device in `chrome.storage.local` under a single extension-scoped key (`aepNavigatorState`). Nothing is synced to external servers or cloud databases.
- **How to delete your data:**
  - Click **Settings → Clear All Data** inside the AEP HUD dock to wipe all locally stored workspace metadata and preferences immediately, **or**
  - Uninstall the AEP HUD extension from `chrome://extensions`, which automatically removes all extension storage.

---

## 3. Network Requests & Host Permissions

AEP HUD contains **no remote code** and makes **zero requests to any developer-owned or third-party server**. Its `host_permissions` in `manifest.json` are restricted solely to the four official Adobe domains required for workspace discovery and navigation:

| Official Adobe Host | Purpose |
|---|---|
| `https://experience.adobe.com/*` | Renders the in-page AEP HUD floating dock and reads navigation links from the active AEP UI |
| `https://ims-na1.adobelogin.com/ims/organizations/*` | Lists the Adobe organizations your active session is entitled to access |
| `https://exc-unifiedcontent.experience.adobe.net/api/gql/app/shell/graphql*` | Fetches organization display metadata and solution entitlements from the Experience Cloud shell |
| `https://platform.adobe.io/data/foundation/sandbox-management/*` | Lists sandboxes (name, key, type) for each entitled organization |

---

## 4. Chrome Permissions Justification

AEP HUD requests only the minimum Chrome permissions necessary to function:

- **`storage`:** Saves your discovered org/sandbox navigation index, favorites, hidden items, and dock layout locally in `chrome.storage.local`.
- **`scripting`:** Injects the AEP HUD overlay and performs active-tab Adobe session/navigation reads strictly on `https://experience.adobe.com/*`.

AEP HUD intentionally does **not** request broad permissions such as `<all_urls>`, `cookies`, `history`, `bookmarks`, `webRequest`, or `downloads`.

---

## 5. Data Sharing, Sale, & Chrome Web Store Limited Use

- AEP HUD does **not** sell, rent, trade, or transfer any user data to third parties.
- AEP HUD does **not** use data for advertising, profiling, creditworthiness, or AI/ML model training.
- The use of information received from Chrome APIs strictly adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq/), including the Limited Use requirements.

---

## 6. Changes to This Policy & Contact

If this Privacy Policy is ever updated, the revised version and effective date will be published at this URL before any corresponding extension release.

Questions, privacy reviews, or security inquiries?
- **GitHub Issues:** [https://github.com/analyticsmentor/aep-hud/issues](https://github.com/analyticsmentor/aep-hud/issues)
- **Email:** `rajdeep91@outlook.com`

---

## 7. Terms of Use & Warranty Disclaimer

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF, OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

*AEP HUD is an independent community tool and is not affiliated with, sponsored by, or endorsed by Adobe Inc.*
