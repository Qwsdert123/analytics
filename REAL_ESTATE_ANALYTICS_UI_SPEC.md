# Real Estate Analytics UI — Functional Specification (SALE & RENT)

## 1) Product Identity
This product is a **real estate market intelligence platform**, not a listing browser.
The map is the primary analytical surface. Charts and rankings are tightly coupled to map selection and hover context.

---

## 2) Core Analytics Philosophy
- All analytics are computed from **pre-aggregated daily metrics**.
- UI interactions are **slice/filter only** (no expensive recalculation in browser).
- Exploration follows hierarchy: **Country → Voivodeship → City → District**.
- All views support **SALE** and **RENT** modes with mode-specific metrics.
- System answers:
  - What is the market doing now?
  - How is it changing over time?
  - Where is it cheap / expensive / risky?
  - Is this a good investment area?

---

## 3) Global Sticky Filters (Apply Everywhere)

### 3.1 Location
- Country (default: Poland)
- Voivodeship (multi-select)
- City (multi-select)
- District (multi-select)

### 3.2 Property
- Deal type: Sale | Rent
- Property type:
  - Sale: apartment, house
  - Rent: apartment, room, house
- Market type (Sale only): primary | secondary
- Rent period (Rent only): monthly | daily

### 3.3 Physical Attributes
- Area bucket (e.g. 30–40, 40–50, 50–70 m²)
- Rooms bucket (1, 2, 3, 4+)

### 3.4 Price Filters
- Sale: price/m² bucket
- Rent: monthly rent bucket

### 3.5 Time
- Last 7 days
- Last 30 days
- Last 90 days
- Custom range

---

## 4) Layout Paradigm (Mandatory)
Replace card-heavy dashboard with split-canvas analytical workspace.

### Desktop Layout
1. Sticky global controls on top
2. Two-column core workspace:
   - Left: Analytics panel (30–40%)
   - Right: Interactive map (60–70%)
3. Deep-dive analytics section beneath (scrollable within content area)

Design constraints:
- No KPI-card-dominated first screen
- No one-chart-at-a-time paradigm
- No full-page travel to reach core analytics

---

## 5) Map Stack (Mandatory)

### 5.1 Basemap: Mapbox GL JS
Use Mapbox GL JS for:
- Vector basemap of Poland
- Administrative boundaries and labels
- Navigation: pan/zoom/pitch
- Neutral, analytical map styling

### 5.2 Analytical Layers: deck.gl only
All analytical data overlays must be implemented with deck.gl layers.

Required layers:
1. **GeoJsonLayer** (choropleth polygons)
   - Level: voivodeship/city/district based on zoom
   - Fill: median sale price/m² or median rent
   - Auto-highlight + smooth transitions

2. **ScatterplotLayer** (city bubble layer)
   - Radius: active listing count
   - Color: 30-day price change or volatility

3. **HeatmapLayer** (supply density)
   - Density by listing concentration

4. **Animated ScatterplotLayer** (activity pulse)
   - Pulsing markers for new and removed listings

---

## 6) Map as Input Controller (Critical Interactions)
- Click region → applies filters globally
- Hover region → highlights matching chart traces/rows
- Box/lasso selection using deck.gl picking
- Zoom-level-driven aggregation granularity (country → district)
- Drill-down is in-place (no page reload)

---

## 7) Always-Visible Core Analytics Panel
Display all key charts simultaneously:

1. **Price trend** (median + optional avg + p25/p75 band)
2. **Supply dynamics** (active bars + new/removed lines)
3. **Price distribution histogram** (click bucket filters all)
4. **Volatility trend** (price change %, price drops/day, median delta)

Interactions:
- Hover tooltips with exact values
- Legend toggles for series
- Local zoom + brush where applicable

---

## 8) Deep-Dive Analytics (Scrollable Section)
- Price vs supply scatter plot
- Momentum vs volatility quadrant
- Regional ranking tables (sortable)
- Investor mode views:
  - Yield heatmap
  - Yield rankings
  - Price vs yield scatter

Ranking columns:
- Region name
- Median price
- 30d price change
- Listings count
- Volatility score

---

## 9) Cross-Highlighting (Must Have)
Bidirectional synchronization across map and analytics:
- Hover chart series/point → highlight matching region layer on map
- Hover map region/point → highlight relevant chart line/bar and table row
- Select histogram bucket → emphasize matching regions and ranking rows

---

## 10) KPI Strip (Compact, Not Dominant)
Use a compact, single-row summary strip above analytics:
- Active listings
- New listings (7d/30d)
- Removed listings (7d/30d)
- Average price
- Median price
- Price change (MoM/30d)

KPIs update with global filters but should not dominate layout.

---

## 11) Mode-Specific Metrics

### Sale Mode
- Core price metric: price/m²
- Market type: primary/secondary
- Investor metric denominator: median sale price

### Rent Mode
- Core price metric: monthly rent (or daily when selected)
- Property includes room type
- Investor metric numerator: median rent

---

## 12) Advanced Investor and Risk Analytics

### 12.1 Yield Estimation
Estimated yield = median rent / median sale price

Presentation:
- Choropleth/heatmap mode on map
- Ranking table
- Scatter plot (price vs yield)

### 12.2 Risk Signals
Based on listing_risk_signals_* aggregates:
- % elevated risk listings
- Risk distribution by district
- Time-series of high-risk listing counts

---

## 13) Seller & Lifecycle Analytics

### 13.1 Seller Concentration
- Owner vs agency share
- Trend over time

### 13.2 Listing Lifecycle
- Average days on market
- Lifetime distribution
- Time to first price drop

---

## 14) UX & Visual Direction
- Analytical, professional, investor-grade language
- Purposeful color encoding (semantic, not decorative)
- Smooth but subtle transitions
- Tooltips for explanations (not text-heavy panels)

Avoid:
- Overly white generic SaaS card grid
- Decorative visuals without analytical utility

---

## 15) Performance Targets
- Map interaction latency: < 200 ms
- Global filter update latency: < 300 ms
- No full-page reloads
- Progressive rendering for heavy layers/dense datasets

---

## 16) Acceptance Criteria
1. Map occupies majority width and acts as control surface.
2. All analytical overlays are deck.gl layers over Mapbox GL JS basemap.
3. Global filters update map + charts together.
4. Cross-highlighting works both directions.
5. SALE/RENT mode toggles metric definitions correctly.
6. Drill-down path follows country→voivodeship→city→district.
7. Performance thresholds are met under expected load.
