# Bray Lake Interactive Platform — Scoping Plan

**Client:** Machar Lake Stewards Association (MLSA)
**Grant:** Bray Lake Youth Engagement, Applied Learning and Conservation Initiative (2027–2029)
**Grant application due:** December 8, 2026. MLSA needs preliminary input "in the coming days."
**Prepared:** December 3, 2026

---

## 1. Verdict: build, buy, or glue?

**Mostly glue, with a thin custom layer. No single product covers the whole brief.**

About 70% of what MLSA describes already exists in established, free or cheap platforms. What
doesn't exist off the shelf:

1. A single branded front end that combines them.
2. A moderated community photo-submission workflow for shoreline and forest photos.
3. A "template" that can be cloned for Deer Lake and Lake Scugog.

The closest all-in-one option is the **Esri ArcGIS stack** (ArcGIS Online + Hub + StoryMaps +
Survey123 + Experience Builder). It can do nearly everything with little code, but it brings
licensing, credit costs and vendor lock-in, and it is harder to turn into a reusable multi-lake
template.

**Recommendation: an open-source, config-driven template (Option C below), with no ArcGIS
dependency.** Build a lightweight web app on open-source tools (MapLibre, Astro, PostGIS) that
pulls data from existing free community-science platforms rather than rebuilding them. Residents
keep using the tools they already know, such as iNaturalist. The custom code stays small and
maintainable, there are no licence renewals, and each new lake becomes mostly a config file plus
data. ArcGIS users at partner universities can still use the data through open GeoJSON/CSV URLs
(§3a).

---

## 2. Existing tools, mapped to each requirement

| Requirement | Existing tool(s) | What's left to build |
|---|---|---|
| **Base map of lake + watershed** | Ontario GeoHub / LIO open data: Ontario Hydro Network (waterbodies, streams), Ontario Watershed Boundaries, Ontario Imagery. Fish ON-Line may have depth contours (check). Licensed under the Open Government Licence – Ontario. | Download, clip to the Bray Lake watershed, style, and serve as vector tiles or GeoJSON. |
| **Water quality (phosphorus, clarity) over space and time** | **Ontario Lake Partner Program (LPP)** on data.ontario.ca: total phosphorus 2002–2024 and Secchi depth 1980–2024, as CSV, updated yearly. **DataStream** (Great Lakes DataStream): a free, open water-quality hub with a WQX-based schema. **Water Rangers**: free community data platform plus test kits, already used by lake associations, and it syncs to DataStream. | Ingest LPP, DataStream and MLSA's own data. Show stations on the map, time-series charts, and thresholds (e.g., the provincial phosphorus guideline). Recommend MLSA publish its own data to DataStream so it gets an open, citable home. |
| **iNaturalist observations** | iNaturalist (Canada site run by the Canadian Wildlife Federation and the Royal Ontario Museum). Create a **"Bray Lake" collection project** using a place boundary. Public API v1 (≈60 requests/minute max, ~1 request/second recommended; build in backoff). Embeddable widgets exist. | A nightly sync job into a local cache. Map clustering, a species list, a photo gallery with CC attribution, and project stats for the KPIs. Respect obscured coordinates for at-risk species and don't try to show exact locations. |
| **Wildlife habitat and observations** | iNaturalist (above). Optionally existing provincial habitat layers from LIO. | Mostly covered by the iNaturalist module. |
| **Wildlife camera images and videos** | **Wildlife Insights** (AI species ID, free for most users; a paid tier now applies to some organizations; contributor approval needed). **MegaDetector** (open-source AI that filters out empty frames). **Zooniverse** (volunteers classify images, a good student-engagement hook). YouTube or Vimeo for video. | A curated gallery (tag, caption, link to map location) and an upload/curation workflow for volunteers. Keep the raw trap archive in Wildlife Insights or bulk storage, and publish only curated highlights. |
| **Community shoreline and forest photos** | **Survey123** (Esri), **KoBoToolbox** (free for nonprofits), **Epicollect5** (free), and QField / Mergin Maps for field crews. iNaturalist doesn't fit habitat or shoreline photos well. | **This is the most custom piece.** A mobile-friendly upload form (photo, location, category, consent), a moderation queue, EXIF/location handling and image resizing. Option: use KoBo or Epicollect for collection and only build the display side. |
| **Story-map presentations** | **ArcGIS StoryMaps** (best-in-class, needs ArcGIS), Knight Lab StoryMapJS (free), Shorthand (paid), the open-source MapLibre/Mapbox "storytelling" scrollytelling template. | A scrollytelling component driven by CMS content, so MLSA staff and students can write stories without a developer. Alternatively, embed StoryMaps made by university partners. |
| **Videos, reports, educational resources, project updates** | MLSA's existing website (if any), YouTube, and a headless CMS (Decap, Directus, Payload) or WordPress. | A content model (resources, reports, updates, videos) and a resource library with download tracking. |
| **Engagement metrics / KPIs** | Plausible or Umami (privacy-friendly analytics, can be self-hosted), or GA4. The iNaturalist API gives project counts. | A small "impact dashboard" page that pulls each KPI automatically, to support grant reporting. |

### Notes on Esri licensing (researched December 3, 2026; considered, not recommended)
Kept for reference, in case MLSA or a reviewer asks why ArcGIS wasn't used.
- **Esri Canada runs its own Nonprofit Organization Program.** Eligibility: a non-profit or
  charity registered with the CRA, operating not-for-profit, with a specific conservation,
  humanitarian or community-service mission. **MLSA should qualify.** Not eligible: commercial,
  government, economic-development and education institutions (schools and universities).
  Esri Canada decides eligibility case by case.
- **Pricing is not public in Canada.** Esri's US nonprofit flyer lists **$100 USD per year each
  for ArcGIS Online and ArcGIS Pro**, and $2,000 per year for ArcGIS Enterprise (per 16-core
  licence). The flyer's layout makes it unclear exactly which item each price applies to, and
  how many user types and credits are included is not confirmed. Third-party sites quote the same
  $100/year figure, so it is consistent but unverified for Canada.
- **Don't use regular commercial pricing as a stand-in.** Without the program, an ArcGIS Online
  Creator user is roughly $550–760 USD per user per year. Esri Canada's individual/personal plans
  explicitly exclude use for nonprofits, so they aren't an option.
- **Budget line for the grant:** about $150–500 CAD/year for ArcGIS (nonprofit rate plus a
  buffer for credits), pending Esri Canada's quote. Have MLSA apply early, because approval takes
  time. Contact: nonprofit_inquiry@esri.com, or Esri Canada directly.
- **Credits:** hosted feature storage, scheduled ArcGIS Notebooks and Data Pipelines all consume
  credits. Bray Lake's data volumes are small, so storage is cheap. Avoid running the sync jobs
  inside ArcGIS if ArcGIS is ever used.
- **University partners** aren't eligible for the nonprofit program, but usually have campus
  licences. Whether those licence terms allow a public community portal is unclear, so it's
  safer for the portal's ArcGIS org to be **MLSA's own**.

---

## 3. Architecture options

### Option A: ArcGIS-centric (low-code)
- ArcGIS Hub or Experience Builder site, StoryMaps, Survey123 for submissions, hosted feature
  layers for water quality.
- iNaturalist data synced into a feature layer by a scheduled Python notebook (uses credits) or an
  external script.
- **Pros:** fastest to stand up, familiar to university GIS staff, strong StoryMaps, little
  custom code to maintain.
- **Cons:** recurring licences and credits, lock-in, limited UX control, multi-lake templating
  only through ArcGIS Solutions or manual cloning, and content ownership tied to one org account.
- **Effort:** ~150–250 hours, plus Esri licensing.

### Option B: Fully custom open-source
- MapLibre GL JS front end, PostGIS backend, custom auth, uploads, CMS and stories.
- **Pros:** full control, no licences, multi-tenant from day one.
- **Cons:** the most build effort and the largest maintenance burden for a small nonprofit after
  the grant ends.
- **Effort:** ~450–650 hours.

### Option C (recommended): Open-source, config-driven template
Unlike Option B, this doesn't rebuild what free platforms already do well (iNaturalist,
DataStream, Lake Partner). It builds only the glue, the front end and the submission workflow.

- **Front end:** static-first site (e.g., Astro, or Next.js with static export) plus MapLibre GL JS
  and a lightweight chart library. Each lake is a `lakes/<lake>.yaml` config: bounds, layers,
  stations, iNaturalist project ID, branding.
- **Data layer:** scheduled ETL jobs (GitHub Actions or cron) pull LPP CSVs, DataStream data and
  the iNaturalist project into versioned GeoJSON/JSON. No live dependency on third-party APIs at
  page load.
- **Dynamic pieces:** a managed Postgres + storage + auth service (e.g., Supabase in a Canadian
  region) only for community photo submissions and moderation.
- **Content:** a git-based CMS (Decap or Keystatic) so MLSA staff and students can edit stories,
  resources, videos and updates without touching code.
- **Media:** images in object storage behind a CDN; videos on YouTube or Vimeo.
- **Analytics:** Plausible or Umami, plus an automated KPI page.
- **Pros:** no licences, low hosting cost, small custom surface area, residents keep using
  iNaturalist and water-monitoring platforms (which raises the KPI numbers), and the "template"
  story the grant wants is real. Open data URLs let ArcGIS-using partners consume everything
  without MLSA needing an Esri account.
- **Cons:** no ArcGIS StoryMaps-level no-code authoring for university GIS staff, and maintenance
  falls on a developer rather than a vendor (mitigated by the retainer and handover docs).
- **Effort:** ~300–450 hours (breakdown below).

#### Proposed stack
| Layer | Choice | Why / alternatives |
|---|---|---|
| Site framework | **Astro** (static output, MDX content collections, islands for interactive parts) | Fast, cheap to host, and content lives as files. Alt: SvelteKit or Next.js static export. |
| Map | **MapLibre GL JS** | Open-source vector maps, the standard Mapbox GL fork. Alt: Leaflet for simpler needs. |
| Basemap | **Protomaps PMTiles** (a single file on object storage, no tile server) or **OpenFreeMap** | No per-view fees. OpenStreetMap data, attribution required. |
| Lake / watershed layers | Ontario GeoHub data → clip with GDAL/geopandas → **tippecanoe** → PMTiles or GeoJSON | Built once per lake by a script, so it fits the template. |
| Aerial imagery (optional) | Ontario imagery services (check terms) or EOX Sentinel-2 cloudless | Confirm licence terms before committing. |
| Charts | **Observable Plot** or ECharts | Time series for phosphorus and Secchi depth, with guideline lines. |
| Story maps | **MDX stories + Scrollama + MapLibre** ("scrollytelling") | Replaces ArcGIS StoryMaps: authors write Markdown with map "steps" (fly to, show layer). |
| CMS | **Decap CMS** or **Keystatic** (git-based, free) | MLSA edits through a web UI, and every edit is a git commit. |
| Submissions + moderation | **Supabase** (Postgres/PostGIS, storage, auth, row-level security; Canadian region) + a small admin page | Alt (less code): **KoBoToolbox** form, with the ETL pulling only records marked "approved" through the Kobo API. |
| Media | **Cloudflare R2** or Backblaze B2 behind a CDN; **YouTube/Vimeo** for video | Cheap storage with low or no egress fees. |
| ETL | **Python** (pyinaturalist, pandas, geopandas) on **GitHub Actions** cron | Free at this scale. Data versioned in git. |
| Hosting | **Cloudflare Pages** or Netlify | Free or near-free for static sites. |
| Analytics | **Plausible** (hosted) or **Umami** (self-hosted) | No cookie banner needed. Feeds the KPI page. |

#### What replaces each ArcGIS piece
| ArcGIS piece | Open-source replacement |
|---|---|
| ArcGIS Hub / Experience Builder | Astro site + MapLibre |
| StoryMaps | MDX + Scrollama scrollytelling component |
| Survey123 | Supabase form + moderation UI, or KoBoToolbox |
| Hosted feature layers | Versioned GeoJSON/CSV from the ETL, plus PostGIS for submissions |
| Dashboards | KPI page built with Observable Plot from ETL + analytics data |
| Living Atlas basemaps | Protomaps / OpenFreeMap + Ontario GeoHub open data |

---

## 3a. How the API fetches integrate (applies to all options)

**Principle: fetch once, on a schedule, outside the front end, and publish normalized data that
any front end can use.** Don't have the browser call iNaturalist or DataStream directly on every
page load. That runs into rate limits (~60 requests/minute on iNaturalist), slows pages down, and
breaks when an upstream service has an outage.

```
                      ┌──────────────────────────── nightly / weekly ETL job ────────────────────────────┐
 iNaturalist API ───► │ fetch → normalize to common schema → validate → diff → write GeoJSON/JSON + CSV │
 Lake Partner CSVs ─► │ (Python, e.g. pyinaturalist + pandas/geopandas; runs in GitHub Actions or cron)  │
 DataStream ────────► │                                                                                    │
 MLSA spreadsheets ─► └──────────────┬────────────────────────────────────────┬──────────────────────────┘
                                     │                                        │
                    (a) static files on CDN / object store     (b) public "open data" URLs + CSV
                        e.g. /data/bray/inat.geojson               downloads for researchers
                                     │                                        │
                       Custom site (MapLibre) reads directly     Partners' tools: QGIS, R/Python,
                                                                 ArcGIS (add layer by URL)
```

### Per source
| Source | How to fetch | Cadence | Notes |
|---|---|---|---|
| **iNaturalist** | API v1 `GET /observations?project_id=<bray-lake>&updated_since=<last_run>&per_page=200`, paged by `id_above`. Python: `pyinaturalist` (has built-in rate limiting). | Nightly, incremental | Store observation ID, taxon, date, public lat/long, `geoprivacy`/`obscured`, photo URLs and license codes, and the observer's login (for attribution). Use `/observations/species_counts` and project stats for the KPIs. Drop photos without a CC licence from galleries. |
| **Lake Partner Program** | Download the TP and Secchi CSVs from data.ontario.ca and filter to Bray Lake's station IDs. | Yearly (the data is published once a year), check monthly | Pin the resource URLs and alert if the schema changes. Keep raw copies in the repo for reproducibility. |
| **DataStream** | DataStream API (needs an API key; request one from the DataStream team) or a CSV export. | Weekly / after sampling | Also recommend MLSA **upload** its own sampling there, so DataStream is the single source of truth for MLSA water data. |
| **MLSA's own data** | Google Sheet or CSV with a fixed template, read by the ETL job. | On change | Validate types, units and station IDs, and fail loudly on bad rows. |
| **Community photos** | Custom: written straight to the submissions DB (Supabase). KoBoToolbox route: the ETL pulls approved submissions through the Kobo API. | Real time (custom) / nightly (Kobo) | Only *approved* records get exported to the public layer. |

### Interop for partners who use ArcGIS (no Esri account needed by MLSA)
University partners can consume the published GeoJSON/CSV URLs directly: in ArcGIS Online, *Add
layer from URL* with "Automatically refresh layer" turned on re-reads the file on each map open.
QGIS, R and Python users can do the same. The files must be served over HTTPS with CORS enabled.
If a partner later wants the data as a hosted feature layer in *their own* ArcGIS org, a small
optional step can push it there with the ArcGIS API for Python, at their cost. That isn't in the
base scope.

### Why this design helps the template goal
- One ETL codebase, parameterized per lake (`lakes/deer.yaml` → iNaturalist project ID, LPP
  station IDs, watershed polygon).
- The output schema is the contract: the custom site, the KPI dashboard, partners' GIS tools and
  researchers (CSV downloads) all read the same files.
- Every run is logged and versioned (git history of the data), which gives an audit trail for
  grant reporting ("N observations integrated as of date X").
- Upstream outages don't take the site down; it serves the last good snapshot.

### Effort impact
Already covered in workstreams 3–4 of the estimate. Publishing the open-data URLs and CSV
downloads adds only a few hours. The ArcGIS push isn't needed.

---

## 4. Work breakdown and estimate (Option C)

Assumed rate: **$110 CAD/hr** (adjust to your own). Ranges reflect unknowns in data readiness
and scope.

| # | Workstream | Hours (low–high) |
|---|---|---|
| 1 | Discovery, data inventory, requirements, UX wireframes | 25–40 |
| 2 | Base map and watershed layers (GeoHub data, clipping, styling, tiles) | 20–30 |
| 3 | Water quality module (LPP, DataStream and MLSA ingest; station map; time-series; thresholds) | 40–60 |
| 4 | iNaturalist integration (project setup, sync job, map, gallery, species list, attribution) | 30–45 |
| 5 | Community photo submissions (form, uploads, location, consent, moderation queue, spam control) | 50–80 |
| 6 | Wildlife camera gallery (curation workflow, tagging, video embeds, optional Wildlife Insights link) | 25–40 |
| 7 | Story maps, CMS and educational resource library | 40–60 |
| 8 | Analytics and automated KPI / impact dashboard | 15–25 |
| 9 | Multi-lake templating (config, theming, setup docs for Deer Lake and Scugog) | 20–30 |
| 10 | Accessibility (WCAG 2.0 AA / AODA), mobile QA, testing | 25–40 |
| 11 | Deployment, training for MLSA staff, volunteers and teachers; handover documentation | 20–30 |
| | **Subtotal** | **310–480 h** |
| | Project management and meetings (~10%) | 30–48 h |
| | **Total** | **~340–530 h** |

### Budget figures for the grant (CAD, before HST)

| Tier | Scope | Development | Notes |
|---|---|---|---|
| **MVP / Phase 1** | Items 1–4, 7 (basic), 8, 11 | **$18,000–25,000** | Map, water quality, iNaturalist, simple stories and resources. Photos and camera images curated by MLSA, not public uploads. |
| **Standard (recommended ask)** | All items | **$38,000–55,000** | The full brief, built as a reusable template. |
| **Standard + contingency** | All items, plus 15% contingency | **$44,000–63,000** | Recommended line item for a 2027–2029 grant. |

**Recurring operating costs (per year, approximate):**
- Hosting, database, storage and CDN: $300–1,500 (e.g., Supabase Pro ≈ $25 USD/month; Cloudflare
  Pages free tier; R2 storage pennies per GB)
- Domain, email and analytics: $100–300
- **No GIS licence fees** (open-source stack)
- Optional Wildlife Insights tier: confirm with the vendor
- Maintenance retainer (updates, data refresh checks, moderation support), about 4–6 h/month:
  **$5,000–8,000/yr**. Grant reviewers like to see a sustainability line.

**Each additional lake (Deer, Scugog) on the template:** roughly **$8,000–15,000**, mostly data
preparation, content and local configuration. This is the "reduced future development cost"
MLSA wants to show the Ontario Trillium Foundation.

---

## 5. Timeline (if funded)

Assumes part-time development of about 10–15 h/week starting in early 2027.

| Phase | Months | Deliverable |
|---|---|---|
| 0. Grant award, contract, kickoff | — | Signed scope and data-sharing agreements |
| 1. Discovery and design | 1–1.5 | Data inventory, wireframes, iNaturalist project live, MLSA data in DataStream |
| 2. Core map, water quality, iNaturalist | 2–2.5 | **Public beta** for the summer 2027 field season |
| 3. Submissions, camera gallery, CMS, stories | 2–3 | Full feature set, volunteer and student onboarding |
| 4. KPI dashboard, accessibility, template hardening, training | 1–1.5 | v1.0 launch, documentation |
| 5. Operate and iterate (2028–2029) | ongoing | Seasonal data refreshes, new stories, Deer Lake / Scugog rollout if funded |

**Total build: about 6–8 months of elapsed time.** Aim for the public beta before the summer
field season so students and volunteers can start contributing.

---

## 6. The proposed performance indicators

How each KPI would be measured, and caveats:

| KPI | Measured by | Comment |
|---|---|---|
| Water-quality monitoring locations displayed | Count of stations in the dataset | Depends on existing LPP and MLSA stations. Set the target after the data inventory. |
| iNaturalist observations integrated | iNaturalist project API (observation and species counts, observers) | Easy and automatic. Also report **species count** and **number of observers**, which are stronger engagement metrics. |
| Community photo submissions | Submission database (approved / total) | Automatic. |
| Wildlife camera images and videos uploaded | Gallery and media counts | Distinguish "captured" from "published." |
| Educational resources accessed | Analytics events (downloads, video plays, story views) | Automatic with event tracking. |
| Website traffic and engagement | Plausible or Umami (visitors, pages, time on page, returning visitors) | Automatic. |
| Participating students and volunteers | **Not measurable from the website alone** | Needs event sign-in sheets, iNaturalist observer counts, or opt-in volunteer registration. Avoid accounts for minors. |

These can all be shown on a live public "Impact" page, which strengthens both the application and
the final report.

---

## 7. Risks and considerations to flag early

- **Privacy and consent:** shoreline photos often show private property and people. You need a
  consent checkbox, people-blurring or a moderation policy, and location fuzzing for residences.
- **Youth participants:** if students are under 18, avoid personal accounts and collect only
  minimal data (PIPEDA and school board policies). Use teacher-mediated submissions.
- **Sensitive species:** never undo iNaturalist coordinate obscuring. Don't publish exact
  camera-trap locations for sensitive species.
- **Data licensing:** LPP and Ontario GeoHub data use the Open Government Licence – Ontario
  (attribution required). iNaturalist photos carry each user's chosen CC licence, so display
  attribution and exclude "all rights reserved" images.
- **Accessibility:** follow WCAG 2.0 AA (AODA standard). Maps need text and table alternatives.
- **Language:** decide whether French content is in scope, since it affects CMS and budget.
- **Moderation burden:** someone at MLSA must own the review queue. Budget volunteer time.
- **Sustainability:** who pays hosting and maintenance after 2029? Plan this before launch.
- **Data residency:** prefer Canadian-region hosting for submissions (good optics for funders).
- **Scope creep:** the consortium has 9 partners. Agree on one decision-maker and a change process.

---

## 8. Questions to send back to MLSA

1. What water-quality data exists for Bray Lake besides the Lake Partner Program (MLSA's own
   sampling, university datasets), and in what format?
2. Does MLSA already have a website/CMS or a domain? Do partner universities use ArcGIS or QGIS
   (so open-data formats can match what they use)?
3. Are there existing wildlife cameras? Roughly how many images per season, and who curates them?
4. Who will moderate submissions and maintain content after launch?
5. Is French-language content required?
6. What total budget envelope is the grant likely to support for this component?
7. Will students be submitting directly, and what are the school board's rules on student data?
8. Any preference on data ownership and hosting (MLSA-owned accounts vs. developer-managed)?

---

## 9. Draft reply points (for the December 8 deadline)

> **1. Preliminary budget:** $38,000–55,000 CAD for the full platform, built as a reusable
> template (plus 15% contingency recommended), or $18,000–25,000 for a Phase 1 MVP. Ongoing
> hosting and maintenance about $5,000–9,000/year. Each additional lake (Deer Lake, Lake Scugog)
> is estimated at $8,000–15,000 once the template exists.
>
> **2. Recommended platforms:** An open-source, template-based web platform (MapLibre mapping,
> no software licence fees) that pulls from established community-science platforms rather than
> duplicating them: **iNaturalist** (a dedicated Bray Lake project), the **Ontario Lake Partner
> Program** and **DataStream** for water quality, Ontario GeoHub base data, and a moderated
> photo-submission tool. All data is also published as open downloads, so university partners can
> use it directly in their own GIS tools (ArcGIS, QGIS, R). Because nothing is licensed, the
> template can be copied to Deer Lake and Lake Scugog at no software cost.
>
> **3. Development time:** About 6–8 months, with a public beta targeted for the 2027 summer
> field season and full launch by fall 2027. Operation and expansion run through 2028–2029.
>
> **4. Interest:** [your answer, availability, and preferred engagement model, e.g., fixed-price
> phases plus a maintenance retainer]
>
> **KPIs:** All proposed indicators can be tracked automatically on a public impact dashboard,
> except participant counts, which should come from program sign-in records.

---

## Sources

- Ontario Lake Partner open data: https://data.ontario.ca/dataset/ontario-lake-partner
- Lake Partner map: https://www.ontario.ca/page/map-lake-partner
- Great Lakes DataStream launch: https://uwaterloo.ca/water-institute/news/great-lakes-datastream-goes-live
- DataStream schema: https://www.github.com/datastreamapp/schema
- Water Rangers: https://waterrangers.com
- Wildlife Insights FAQ (pricing tiers, contributor access): https://wildlifeinsights.org/faq
- iNaturalist API rate-limit discussion: https://forum.inaturalist.org/t/discrepancy-between-documented-rate-limit-observed-rate-limit/8612
- pyinaturalist rate-limit notes: https://pyinaturalist.readthedocs.io/en/stable/user_guide/advanced.html
- Esri Nonprofit Program: https://www.esri.com/en-us/industries/nonprofit/nonprofit-program/details
- Esri Canada Nonprofit Organization Program (eligibility): https://www.esri.ca/en-ca/about/sustainable-prosperity/nonprofit-program
- Esri nonprofit pricing flyer (US): https://www.esri.com/content/dam/esrisites/en-us/media/fliers/nonprofit-program-pricing.pdf
- ArcGIS Online user-type pricing: https://www.esri.com/en-us/arcgis/products/user-types/buy
- Esri Canada ArcGIS Online store (personal-licence restrictions): https://www.esri.ca/en-ca/store/products/buy/arcgis-online
- ArcGIS auto-updating CSV/GeoJSON layers: https://www.esri.com/arcgis-blog/products/arcgis-online/mapping/auto-update-csv-geojson-georss
- ArcGIS Online refresh interval: https://doc.arcgis.com/en/arcgis-online/create-maps/set-refresh-interval-mv.htm
- Esri nonprofit eligibility: https://www.esri.com/en-us/industries/sustainability/nonprofit-program/eligibility

*The estimates are preliminary, for grant-budgeting purposes only. Revisit them after discovery,
once the data inventory and the moderation and ownership answers are known.*
