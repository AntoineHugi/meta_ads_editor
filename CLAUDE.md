# Meta Ads Bulk Editor — CLAUDE.md

## Project Overview

A local desktop application (Electron + React + TypeScript) that provides a clean, fast bulk-editing interface for Meta (Facebook) Ads — filling the gap left by Meta's poor native UI. Inspired by the Google Ads Editor workflow: load your account, make changes in a structured interface, review, then push live.

Built initially as a personal tool for a freelance performance marketing workflow, with potential to evolve into a small SaaS product.

---

## Core Use Case

At the end of each month, the user receives a new set of creative assets (typically 6 versions, not all available in all sizes — some square-only, some square + vertical + horizontal). The monthly workflow is:

1. Pause all ads from the previous month
2. Duplicate those ads for the new month
3. Swap in the new creative assets (respecting format availability per asset)
4. Update ad copy if the offer has changed
5. Review all pending changes
6. Push everything live in one action

This currently happens one ad at a time inside Meta Ads Manager, which is slow and error-prone. This tool replaces that with a bulk-editing interface.

---

## Tech Stack

- **Runtime:** Electron (local desktop executable, no hosting required)
- **Frontend:** React + TypeScript
- **Styling:** Tailwind CSS
- **State management:** Zustand (lightweight, no boilerplate)
- **Meta API communication:** Electron main process (Node.js) via `axios` or native `fetch`
- **Local storage:** Electron Store (for access token, account ID, preferences)
- **Bundler:** Vite (with `electron-vite`)
- **Packaging:** `electron-builder` → produces `.dmg` (Mac) and `.exe` (Windows)

---

## Project Structure

```
meta-ads-editor/
├── src/
│   ├── main/                  # Electron main process
│   │   ├── index.ts           # App entry point, window creation
│   │   ├── metaApi.ts         # All Meta Marketing API calls (IPC handlers)
│   │   └── store.ts           # electron-store config (token, account ID)
│   ├── renderer/              # React frontend
│   │   ├── App.tsx
│   │   ├── pages/
│   │   │   ├── Auth.tsx       # Token setup screen
│   │   │   ├── Overview.tsx   # Main campaign/ad table view
│   │   │   ├── Refresh.tsx    # Monthly refresh workflow
│   │   │   └── Review.tsx     # Pending changes review before publish
│   │   ├── components/
│   │   │   ├── AdTable.tsx    # Sortable/filterable table of ads
│   │   │   ├── AssetUploader.tsx
│   │   │   ├── AssetMapper.tsx # Map assets to ads by format
│   │   │   ├── CopyEditor.tsx  # Bulk copy editing panel
│   │   │   └── ChangeQueue.tsx # List of staged changes
│   │   ├── store/
│   │   │   └── useAppStore.ts  # Zustand store
│   │   └── types/
│   │       └── meta.ts         # TypeScript types for Meta API objects
│   └── preload/
│       └── index.ts            # Electron preload / context bridge
├── CLAUDE.md
├── package.json
├── electron-builder.config.js
└── vite.config.ts
```

---

## Meta Marketing API — Key Endpoints

Base URL: `https://graph.facebook.com/v19.0`

### Reading account data
```
GET /{ad-account-id}/campaigns
  ?fields=id,name,status,objective

GET /{ad-account-id}/adsets
  ?fields=id,name,status,campaign_id,targeting,budget_remaining

GET /{ad-account-id}/ads
  ?fields=id,name,status,adset_id,creative{id,name,image_url,body,title,call_to_action}
```

### Pausing ads
```
POST /{ad-id}
  body: { status: "PAUSED" }
```

### Uploading creative assets
```
POST /{ad-account-id}/adimages
  body: FormData with image file
  returns: { hash, url }

POST /{ad-account-id}/advideos
  body: FormData with video file
```

### Creating/updating ad creative
```
POST /{ad-account-id}/adcreatives
  body: {
    name, object_story_spec: { page_id, link_data: { image_hash, message, link, call_to_action } }
  }

POST /{ad-id}
  body: { creative: { creative_id } }
```

### Duplicating an ad
```
POST /{ad-id}/copies
  body: { campaign_id, adset_id, status_option: "PAUSED" }
  returns: { copied_ad_id }
```

### Updating copy
```
POST /{ad-creative-id}
  body: { body: "new copy text", title: "new headline" }
```

---

## Authentication

- Uses a **long-lived User Access Token** or **System User Token** from Meta Business Manager
- Token stored locally via `electron-store` (never leaves the machine)
- On first launch, user is prompted to enter their token and Ad Account ID
- Token validity is checked on startup with a simple `GET /me` call
- No OAuth flow in v1 — user generates the token manually in Meta's Graph API Explorer or Business Settings

---

## Application State (Zustand)

```typescript
interface AppState {
  // Auth
  accessToken: string | null
  adAccountId: string | null

  // Account data (loaded from API)
  campaigns: Campaign[]
  adSets: AdSet[]
  ads: Ad[]
  isLoading: boolean
  lastSynced: Date | null

  // Monthly refresh workflow
  selectedAds: string[]           // ad IDs selected for action
  uploadedAssets: Asset[]         // newly uploaded creatives with format tags
  assetMappings: AssetMapping[]   // which asset maps to which ad duplicate
  pendingCopyChanges: CopyChange[] // copy edits staged but not yet published

  // Change queue (all staged actions before publish)
  changeQueue: Change[]
}
```

---

## Core Types

```typescript
type AdFormat = 'square' | 'vertical' | 'horizontal'

interface Asset {
  id: string
  filename: string
  format: AdFormat
  hash: string      // returned by Meta after upload
  previewUrl: string
}

interface AssetMapping {
  sourceAdId: string       // ad being duplicated
  newAssetId: string       // asset to use in the duplicate
}

interface CopyChange {
  adId: string
  field: 'body' | 'title' | 'call_to_action'
  oldValue: string
  newValue: string
}

type ChangeType = 'PAUSE' | 'DUPLICATE' | 'UPDATE_CREATIVE' | 'UPDATE_COPY'

interface Change {
  id: string
  type: ChangeType
  adId: string
  adName: string
  payload: Record<string, unknown>
  status: 'pending' | 'published' | 'failed'
}
```

---

## Key UI Screens

### 1. Overview (main screen)
- Table showing all campaigns → ad sets → ads, collapsible by level
- Columns: Name, Status, Format, Creative preview (thumbnail), Copy preview, Last modified
- Filterable by campaign, status, format
- Bulk select with checkboxes
- Actions toolbar: Pause selected / Start refresh workflow

### 2. Monthly Refresh Workflow (step-by-step)
**Step 1 — Select ads to retire:** pre-selects all ACTIVE ads, user can deselect exceptions → queues PAUSE actions

**Step 2 — Upload new assets:** drag-and-drop uploader, user tags each asset with its format(s) (square / vertical / horizontal) immediately after upload

**Step 3 — Map assets to duplicates:** for each ad being duplicated, the tool shows available assets filtered by matching format. User confirms or adjusts each mapping. Ads whose format has no matching asset are flagged.

**Step 4 — Update copy (optional):** shows current copy for all ads being created. If the offer changed, user edits copy here — changes apply to all or can be per-ad.

**Step 5 — Review & Publish:** full summary of the change queue (X ads to pause, Y ads to create, Z copy changes). User hits Publish — changes are executed sequentially via the API with a progress indicator. Failures are shown inline without stopping the rest.

### 3. Settings
- Access token management
- Ad Account ID
- Default ad status after duplication (default: PAUSED until review)
- API rate limit display

---

## IPC Architecture (Electron)

All Meta API calls go through the **main process** via IPC to avoid CORS issues and keep the token out of the renderer.

```typescript
// Main process registers handlers:
ipcMain.handle('meta:getAds', async (_, accountId) => { ... })
ipcMain.handle('meta:pauseAds', async (_, adIds) => { ... })
ipcMain.handle('meta:uploadAsset', async (_, filePath, accountId) => { ... })
ipcMain.handle('meta:duplicateAd', async (_, adId, payload) => { ... })
ipcMain.handle('meta:updateCopy', async (_, adId, copy) => { ... })

// Renderer calls via preload bridge:
window.metaApi.getAds(accountId)
window.metaApi.pauseAds(adIds)
```

---

## Development Phases

### v1 — Personal tool (current goal)
- [ ] Electron + Vite + React + TypeScript scaffold
- [ ] Token setup and local storage
- [ ] Load and display campaigns / ad sets / ads from API
- [ ] Bulk pause
- [ ] Asset upload with format tagging
- [ ] Duplicate ads with asset swap
- [ ] Copy editing (bulk and per-ad)
- [ ] Change queue + publish flow
- [ ] Basic error handling and retry on API failure

### v2 — Polish for potential SaaS
- [ ] OAuth login flow (replace manual token)
- [ ] Support multiple ad accounts
- [ ] Auto-updater (`electron-updater`)
- [ ] Change history / audit log
- [ ] User onboarding flow
- [ ] Packaging and distribution (Mac + Windows)

---

## Meta API Notes & Gotchas

- **Ad account ID format:** always prefixed with `act_` (e.g. `act_123456789`)
- **Image upload:** returns a `hash`, not a URL — use the hash when attaching to a creative
- **Duplicating ads:** `POST /{ad-id}/copies` creates the duplicate in PAUSED state — always use `status_option: "PAUSED"` to avoid accidentally going live
- **Creative updates:** you cannot edit an existing creative in place if it's attached to a live ad — create a new creative and attach it
- **Rate limits:** the Marketing API uses a points-based system; for an account with normal spend levels, 50-100 ad operations per session is well within limits
- **API version:** pin to a specific version (e.g. v19.0) and only upgrade intentionally
- **Permissions needed:** `ads_management` and `ads_read` scopes on the access token

---

## Non-Goals (v1)

- No campaign or ad set creation (only ad-level operations)
- No budget or bid management
- No performance reporting or analytics
- No scheduling
- No multi-user / team features
- No cloud sync
