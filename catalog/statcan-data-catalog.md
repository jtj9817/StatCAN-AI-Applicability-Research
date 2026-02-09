# Statistics Canada Data Catalog

> Compiled from live browsing of statcan.gc.ca -- February 2026
> Total data products indexed: **13,127**

---

## 1. Data Product Types

StatCAN organizes its 13,127 data products into five primary content types:

### 1.1 Data Tables (12,374 products)

The dominant data type. These are pre-aggregated statistical tables accessible via the Web Data Service (WDS) API and the website.

| Attribute | Details |
|-----------|---------|
| **Identifier format** | `XX-XX-XXXX-XX` (e.g., `32-10-0359-01`) |
| **Access** | WDS API (REST), web interface, bulk CSV/SDMX download |
| **Format** | CSV, SDMX (Statistical Data and Metadata Exchange) |
| **Structure** | Multi-dimensional pivot tables with geography, time, and subject dimensions |
| **Metadata** | Table description, variable definitions, footnotes, source survey reference |

**Example entry:**
```
Table: 32-10-0359-01
Title: Estimated areas, yield, production, average farm price and total farm
       value of principal field crops, in metric and imperial units
Geography: Canada, Geographical region of Canada, Province or territory
Frequency: Annual
```

### 1.2 Public Use Microdata Files -- PUMFs (157 products)

Individual-level or establishment-level records from surveys, anonymized for public release.

| Attribute | Details |
|-----------|---------|
| **Identifier format** | Catalogue number (e.g., `71M0001X`) |
| **Access** | Download from website (free registration may be required) |
| **Format** | CSV, fixed-width text, SAS/SPSS/Stata syntax files |
| **Privacy** | De-identified, suppressed for small cells, geographic detail limited |
| **Granularity** | Individual respondent level (weighted) |

**Note:** Confidential Microdata Files (not publicly downloadable) are available through Research Data Centres (RDCs) with approved researcher access.

### 1.3 Profiles of a Community or Region (284 products)

Pre-packaged statistical profiles for specific geographic areas.

| Attribute | Details |
|-----------|---------|
| **Access** | Web-based interactive profiles |
| **Scope** | Census profiles, community profiles, health profiles |
| **Geography** | Down to dissemination area level |
| **Key product** | Census of Population Profile, 2021 |

### 1.4 Data Visualizations (246 products)

Interactive visualization tools that present data graphically.

| Attribute | Details |
|-----------|---------|
| **Identifier format** | Catalogue number (e.g., `71-607-X`, `14-20-0001`) |
| **Format** | Web-based interactive dashboards |
| **Examples** | Canadian Labour Market Observatory, COVID-19 statistical portal |

### 1.5 Thematic Maps (71 products)

Geographic visualizations of statistical data.

| Attribute | Details |
|-----------|---------|
| **Format** | Web-based interactive maps |
| **Data source** | Linked to underlying data tables and boundary files |
| **Layers** | Census boundaries, health regions, economic regions, etc. |

### 1.6 Additional Data Types (not in main portal count)

These exist outside the main data search portal:

| Type | Description | Access |
|------|-------------|--------|
| **Census data** | Population/dwelling counts, 2,988 census products | Dedicated census portal |
| **Geospatial boundary files** | Shapefiles, GeoJSON for all geographic levels | Open data portal |
| **Classification systems** | NAICS, NOC, CODR concordance tables | Reference section |
| **Indicator dashboards** | Key indicators (CPI, GDP, unemployment, population) | Homepage + data hubs |
| **Administrative data summaries** | Derived from tax, business register, vital statistics | Various tables |

---

## 2. Subject Domains (31 subjects)

Complete list of StatCAN subject classifications with dataset counts:

| # | Subject | Data Products |
|---|---------|--------------|
| 1 | Agriculture and food | 720 |
| 2 | Business and consumer services and culture | 428 |
| 3 | Business performance and ownership | 1,452 |
| 4 | Children and youth | 1,010 |
| 5 | Construction | 390 |
| 6 | Crime and justice | 291 |
| 7 | Digital economy and society | 333 |
| 8 | Economic accounts | 946 |
| 9 | Education, training and learning | 1,038 |
| 10 | Energy | 133 |
| 11 | Environment | 391 |
| 12 | Families, households and marital status | 902 |
| 13 | Government | 290 |
| 14 | Health | 1,171 |
| 15 | Housing | 665 |
| 16 | Immigration and ethnocultural diversity | 817 |
| 17 | Income, pensions, spending and wealth | 1,034 |
| 18 | Indigenous peoples | 523 |
| 19 | International trade | 306 |
| 20 | Labour | 1,884 |
| 21 | Languages | 795 |
| 22 | Manufacturing | 317 |
| 23 | Older adults and population aging | 78 |
| 24 | Population and demography | 1,149 |
| 25 | Prices and price indexes | 515 |
| 26 | Retail and wholesale | 153 |
| 27 | Science and technology | 508 |
| 28 | Society and community | 550 |
| 29 | Statistical methods | 10 |
| 30 | Transportation | 541 |
| 31 | Travel and tourism | 157 |

> Note: Products can belong to multiple subjects; counts sum to more than 13,127.

---

## 3. Data Hubs (14 thematic hubs)

Curated cross-subject collections with dedicated portals:

1. Accessibility statistics
2. Automotive statistics
3. Canada and the World Statistics Hub
4. Canadian Centre for Energy Information
5. Canadian Internal Trade Data and Information Hub
6. Centre for Municipal and Local Data
7. Climate change statistics
8. Dimensions of Poverty Hub
9. Focus on Canada and the United States
10. Food Price Data Hub
11. Gender, diversity and inclusion statistics
12. Quality of Life Hub
13. Sustainable Development Goals Information Hub
14. Transportation Data and Information Hub

---

## 4. Geographic Granularity (32 levels)

From broadest to most granular:

| Level | Data Products | Typical Use |
|-------|--------------|-------------|
| **Canada** | 6,893 | National aggregates |
| **Province or territory** | 5,589 | Provincial comparisons |
| **Geographical region of Canada** | 1,139 | Regional analysis |
| **Census metropolitan area (CMA)** | 1,029 | Major city statistics |
| **CMA part** | 802 | Intra-metro analysis |
| **Census agglomeration (CA)** | 667 | Mid-size urban areas |
| **CA part** | 496 | |
| **Census division** | 375 | County-equivalent |
| **Census subdivision** | 344 | Municipality-equivalent |
| **Census agricultural region** | 90 | Agricultural zones |
| **Census consolidated subdivision** | 90 | |
| **Economic region** | 75 | Economic zones |
| **Census tract** | 46 | Neighbourhood-level |
| **Health region** | 21 | Health service areas |
| **Federal electoral district** | 19 | Riding-level |
| **Policing district/zone** | 18 | Law enforcement areas |
| **Local health integration network** | 17 | Ontario health admin |
| **Dissemination area** | 14 | Smallest standard area (~400-700 people) |
| **Forward sortation area** | 13 | First 3 digits of postal code |
| **Population centre** | 9 | Urban core areas |
| **Police metropolitan area** | 8 | |
| **Census metropolitan influenced zone** | 8 | Urban influence zones |
| **Peer group** | 7 | Comparable communities |
| **Drainage region** | 6 | Watershed areas |
| **Aggregate dissemination area** | 6 | |
| **Designated place** | 5 | |
| **Public health unit** | 5 | |
| **Population centre part** | 3 | |
| **Major drainage area** | 1 | |
| **Sub-drainage area** | 1 | |
| **Climatic region** | 1 | |
| **Glacier** | 1 | |

---

## 5. Update Frequencies (12 categories)

| Frequency | Data Products | Notes |
|-----------|--------------|-------|
| **Daily** | 9 | Foreign exchange rates, etc. |
| **Weekly** | 32 | |
| **Monthly** | 1,112 | LFS, CPI, trade data |
| **Quarterly** | 728 | GDP, population estimates |
| **Semi-annual** | 102 | |
| **Annual** | 3,234 | Largest regular category |
| **Every 2 years** | 446 | |
| **Every 3 years** | 40 | |
| **Every 4 years** | 132 | |
| **Every 5 years** | 443 | Census cycle |
| **Every 10 years** | 17 | |
| **Occasional** | 3,973 | One-time surveys, special studies |

---

## 6. Programmatic Access

### 6.1 Web Data Service (WDS) API

REST API with 15 methods for programmatic data retrieval:

**Discovery & Metadata:**
| Method | Purpose |
|--------|---------|
| `getAllCubesList` | List all available data tables |
| `getAllCubesListLite` | Lightweight list of all tables |
| `getCubeMetadata` | Full metadata for a specific table |
| `getSeriesInfoFromCubePidCoord` | Series info by table ID and coordinates |
| `getSeriesInfoFromVector` | Series info by vector ID |
| `getChangedCubeList` | Tables updated since a given date |
| `getChangedSeriesList` | Series updated since a given date |

**Data Retrieval:**
| Method | Purpose |
|--------|---------|
| `getDataFromCubePidCoordAndLatestNPeriods` | Data by table ID, coordinates, last N periods |
| `getDataFromVectorsAndLatestNPeriods` | Data by vector IDs, last N periods |
| `getDataFromVectorByReferencePeriodRange` | Data by vector ID and date range |
| `getBulkVectorDataByRange` | Bulk data for multiple vectors |
| `getChangedSeriesDataFromCubePidCoord` | Changed data by table coordinates |
| `getChangedSeriesDataFromVector` | Changed data by vector ID |

**Bulk Downloads:**
| Method | Purpose |
|--------|---------|
| `getFullTableDownloadCSV` | Full table as zipped CSV |
| `getFullTableDownloadSDMX` | Full table in SDMX format |

**Access:** Free, no authentication required for open data.

### 6.2 SDMX (Statistical Data and Metadata Exchange)

International standard for exchanging statistical data. StatCAN supports SDMX for bulk table downloads.

### 6.3 Open Data Portal

StatCAN data is also available through the Government of Canada Open Data portal, with machine-readable formats.

---

## 7. Surveys and Statistical Programs

StatCAN operates **609 surveys and statistical programs** feeding data into the tables and products above. These range from:
- Large-scale recurring surveys (Labour Force Survey, Census of Population)
- Administrative data compilations (tax data, business register)
- One-time special studies
- Satellite accounts and derived estimates

Each survey has an IMDB (Integrated Meta Data Base) record documenting methodology, questionnaires, and data quality.

---

## 8. Catalog Schema Summary

Each StatCAN data product can be described by these attributes:

```yaml
product:
  id: string              # Table number (XX-XX-XXXX-XX) or catalogue number
  title: string           # Full descriptive title (EN/FR bilingual)
  type: enum              # table | microdata | profile | visualization | map
  description: string     # Free-text description
  subjects: list[string]  # One or more of the 31 subject domains
  geography_levels: list[string]  # Geographic granularities available
  frequency: enum         # daily | weekly | monthly | quarterly | semi-annual |
                          # annual | 2yr | 3yr | 4yr | 5yr | 10yr | occasional
  source_survey: string   # Survey or program name (from 609 programs)
  source_code: string     # Survey source code
  release_date: date      # Most recent release
  formats: list[string]   # csv | sdmx | json | shapefile | geojson | web
  access_method: enum     # wds_api | bulk_download | web | rdc_only | request
  access_level: enum      # open | registered | approved_researcher | rdc
  temporal_coverage:
    start: date
    end: date
  bilingual: boolean      # Always true (EN/FR)
```
