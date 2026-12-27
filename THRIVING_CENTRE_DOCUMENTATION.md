# Thriving Centre — Architecture, Data Schema & Next-Step Requirements

---

## 1. Webpage & Data Schema

### A. Webpage Structure & Navigation Flow
```text
Landing Screen ("Who is using Thriving Centre today?")
 ├── [Bypassed automatically if ?mode=youth is in URL]
 │
 ├── 1. Opportunity Seeker ("User" View) — 4 Bottom Tabs
 │    ├── Opportunities   (Search, Category/Area/Radius filters, Haversine sort, Live Overpass fetch)
 │    ├── Map             (Leaflet + OSM street map, radius circle, GPS "Near Me", SVG fallback)
 │    ├── Saved           (Private device-only bookmarks from localStorage/IndexedDB)
 │    └── Centre Info     (Helpdesk address, hours, phone, email, Google Maps directions)
 │
 └── 2. Centre Team / Admin View — 6 Bottom Actions
      ├── Centre & Map    (Centre setup, Nominatim search, Gap overlay, Resource directory)
      ├── Add / Sync      (Opportunity form, Offline Sync Queue, Supabase Cloud Sync, Overpass Import)
      ├── Youth Counts    (Anonymous area cohorts + Admin-only privacy suppression threshold)
      ├── Gaps & Partners (Explainable Gap rules + Partnership pipeline + 1-click Publish)
      ├── Dashboard       (Summary KPIs, 3 CSV Exports, Admin-only Clear All Data)
      └── User View       (Quick switch to preview Opportunity Seeker interface)

Global Sticky Header: Centre Name · Address/Radius · Cloud Synced Pill · Online/Offline Toggle · Sync Queue · ← Back · Switch Role
```

### B. Application State Schema (`appState`)
Stored locally in IndexedDB (`ThrivingCentreHubDB`) + `localStorage` (`tc_app_state_v1`), synced across tabs via `BroadcastChannel`, and pushed to Supabase as JSON:

```json
{
  "version": 1,
  "updatedAt": "2026-12-17T06:00:00.000Z",
  "privacyThreshold": 5,
  "centre": {
    "name": "string",
    "address": "string",
    "phone": "string",
    "email": "string",
    "hours": "string",
    "lat": 12.9716,
    "lng": 77.5946,
    "radiusKm": 9.0
  },
  "categories": [
    "Education",
    "Life Skills",
    "Vocational Training",
    "Internships",
    "Employment",
    "Counselling & Support"
  ],
  "resources": [
    {
      "id": "string",
      "name": "string",
      "category": "string",
      "area": "string",
      "address": "string",
      "lat": 12.9815,
      "lng": 77.6038,
      "offer": "string",
      "eligibility": "string",
      "timings": "string",
      "contactPerson": "string",
      "phone": "string",
      "email": "string",
      "website": "string",
      "activeReach": "Yes | No",
      "publishStatus": "Live for Users | Pending Sync",
      "sourcePartnershipId": "string | null",
      "updatedAt": "ISO timestamp"
    }
  ],
  "youthCounts": [
    {
      "id": "string",
      "area": "string",
      "ageGroup": "10–13 | 14–17 | 18–21 | 22–25",
      "status": "In School / College | Out of School / Seeking Support | In Skill Training | Employed / Interning",
      "count": 0,
      "note": "string (non-identifying)",
      "lat": 12.9562,
      "lng": 77.6122,
      "updatedAt": "ISO timestamp"
    }
  ],
  "partnerships": [
    {
      "id": "string",
      "orgName": "string",
      "area": "string",
      "category": "string",
      "details": "string",
      "contact": "string",
      "status": "Identified | Contacted | In Discussion | Partnered",
      "followUpDate": "YYYY-MM-DD",
      "followUpNote": "string",
      "publishedResourceId": "string | null",
      "updatedAt": "ISO timestamp"
    }
  ]
}
```

### C. Local-Only & Cloud Schemas
- **Local-only keys** (never overwritten by cloud sync):
  - `tc_youth_bookmarks_v1`: `string[]` (saved opportunity IDs)
  - `tc_sync_queue_v1`: `[{ queueKey, entityType, entityId, label, status, errorMessage, updatedAt }]`
  - `tc_cloud_config_v1`: `{ url, key, nominatimEmail }`
  - `tc_geocode_cache_v1` & `tc_overpass_cache_v1`: cached API responses
  - `tc_manual_offline_v1` & `tc_cleared_by_admin_v1`: boolean flags
- **Supabase Table (`public.thriving_centre_state`)**:
  - `id` (`text primary key`, single row `'main_centre'`)
  - `payload` (`jsonb not null`, stores `appState` filtered to `Live for Users` resources)
  - `updated_at` (`timestamptz not null default now()`)

---

## 2. Tech Stack

| Layer | Technology Used | Purpose |
| :--- | :--- | :--- |
| **UI & App Logic** | Vanilla HTML5, CSS3, JavaScript (single `index.html`) | Zero-framework mobile-first SPA; runs directly in browser or over HTTPS |
| **Typography** | Google Fonts (`Plus Jakarta Sans`, `DM Sans`) + system fallback | Readable hierarchy & tabular numbers |
| **Mapping** | Leaflet.js v1.9.4 + OpenStreetMap Tiles + inline SVG fallback | Interactive map, 8–10 km radius ring, 1.2 km gap circles, offline fallback |
| **Geocoding & Live Data** | OpenStreetMap Nominatim API + Overpass API (`overpass-api.de`) | Address lookup (button-triggered, cached) & live nearby facility discovery |
| **Offline Persistence** | IndexedDB (`ThrivingCentreHubDB`) + `localStorage` | Survives offline reloads and stores private youth bookmarks |
| **Cross-Tab Sync** | `BroadcastChannel` API | Instant updates across open tabs on the same device |
| **Multi-Device Cloud Sync** | Supabase REST API (`fetch` with `resolution=merge-duplicates`) | Optional internet sync between staff and youth devices (no custom server) |
| **Exports & Tooling** | Browser `Blob` CSV generator, Vite (dev/build wrapper) | Client-side UTF-8 CSV downloads and static bundling |

---

## 3. What Is Needed to Build a Stronger, Full-Scale Version

### A. Real Content & Data Needed From Your Team
1. **Verified Centre Profile**: Official Centre Name, exact street address, latitude/longitude, helpline phone, email, and walk-in hours.
2. **Vetted Opportunity Directory**: Real local NGOs, vocational institutes, apprenticeship desks, and counselling services (replacing the starter Bengaluru records).
3. **Real Field Survey Counts**: Aggregate neighbourhood youth counts and verified local partner contacts.
4. **Live Cloud Credentials**: A free Supabase project URL and public Anon key (if syncing across multiple phones).

### B. Technical Additions for Production Scale
1. **Real Authentication & Role Security**: Currently, anyone can tap *Centre Team Member* or *Centre Admin* from the landing screen. Adding Supabase Auth (email/password or magic link) and database Row-Level Security tied to user roles will prevent unauthorized edits.
2. **Normalized Database Tables**: Moving from a single `main_centre` JSON row to separate SQL tables (`centres`, `resources`, `youth_counts`, `partnerships`) prevents simultaneous staff edits from overwriting each other and supports multiple centres.
3. **Lightweight Backend Proxy (Node/Express or Edge Functions)**: Needed if you want to connect private/paid directory APIs (or services without browser CORS support), send automated SMS/WhatsApp reminders for partnership follow-ups, or protect secret API keys.
4. **PWA Support (`manifest.json` + Service Worker)**: Allows youth and field staff to install the hub on their phone home screen and load the app shell completely offline without needing a browser URL bar.
5. **Multilingual Support**: Adding local language toggles (e.g., Kannada, Hindi, Tamil) for the Opportunity Seeker interface so youth and families can browse in their preferred language.
