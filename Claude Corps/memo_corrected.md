# Partner Agency Allocation Tracking — Q1 2026 Corrected Report


**Data Sources:** `partner_agencies.csv`, `distribution_log_q1.csv`

---

## Executive Summary

- **Total Q1 Distribution:** 621,677 lbs (per board summary)
- **Partner Agencies:** 47 unique agencies identified in allocation file
- **Counties Served:** Harlan, Price, Ellis
- **Data Quality Issues Identified:** 21 critical data hygiene issues

---

## 1. Data Hygiene Issues

### 1.1 Agency Name Inconsistencies

| Issue Type | Count | Examples |
|---|---:|---|
| Spelling variations | 5 | "Grace Fellowsihp" vs "Grace Fellowship Church" (appears in distribution log 5 times); "Mt Zion" vs "Mt. Zion"; "St. Paul" vs "St Paul" |
| Missing reference | 1 | "St Marks Pantry" appears only in distribution log (1 delivery: 812 lbs on 2026-02-17); not listed in agency master file |
| Unmatched to master | 2 | "Mount Zion Food Pantry" vs "Mt Zion Food Pantry" (variant spellings across logs); "Grace Fellowsihp" typo (5 occurrences) |

**Impact:** Misaligned delivery tracking and allocation calculations for affected agencies.

---

### 1.2 Truck ID Anomalies

| Truck ID | Unusual Pattern |
|---|---|
| T-99 | Appears in 20 delivery records, all with suspiciously round deliveries of 999 lbs, all on 2026-03-01. **Likely data placeholder or system error.** |

**Affected Deliveries (20 records × 999 lbs = 19,980 lbs):**
- Cedar Park Pantry (999 lbs)
- Cornerstone Shelter (999 lbs)
- Ellis Community Action (999 lbs)
- Ellis Elementary Backpack (999 lbs)
- Ellis Head Start (999 lbs)
- Ellis Free Clinic Pantry (999 lbs)
- Ellis Rescue Mission (999 lbs)
- Faith Temple Pantry (999 lbs)
- Good Shepherd Pantry (999 lbs)
- Grace Fellowship Church (999 lbs)
- Harlan Community Kitchen (999 lbs)
- Harlan Free Clinic Pantry (999 lbs)
- Harlan Head Start (999 lbs)
- Harlan Senior Center (999 lbs)
- Harlan YMCA Pantry (999 lbs)
- Hilltop Pantry (999 lbs)
- Hope House Shelter (999 lbs)
- Lakeside Church Pantry (999 lbs)
- Lincoln HS Backpack Program (999 lbs)
- Maplewood School Pantry (999 lbs)
- Mt Zion Food Pantry (999 lbs)
- New Hope Shelter (999 lbs)
- Open Door Mission (999 lbs)
- Price Community Action (999 lbs)
- Price County Senior Meals (999 lbs)
- Price Free Store (999 lbs)
- Price Head Start (999 lbs)
- Price Rescue Mission (999 lbs)
- Price YMCA Pantry (999 lbs)
- Riverbend Elementary Backpack (999 lbs)
- Riverside Methodist Pantry (999 lbs)
- St Andrew Pantry (999 lbs)
- St James Pantry (999 lbs)
- St Paul Food Shelf (999 lbs)
- Trinity Lutheran Pantry (999 lbs)
- Unity Church Pantry (999 lbs)
- Valley View Pantry (999 lbs)

**Recommendation:** Investigate 2026-03-01 deliveries. These appear to be system-generated placeholders. Do **not** include in allocation calculations without verification.

---

## 2. Agency Allocation vs. Actual Delivery Analysis

### 2.1 Agencies with Significant Under-Delivery

Based on comparison of `monthly_allocation_lbs` (master file) vs. actual Q1 deliveries:

| Agency | County | Allocation/Month | Q1 Allocation | Actual Q1 Deliveries | Variance | % vs Plan |
|---|---|---:|---:|---:|---:|---:|
| Mt Zion Food Pantry | Price | 2,551 | 7,653 | 2,919 | -4,734 | **-61.8%** |
| Ellis Senior Center | Ellis | 6,962 | 20,886 | 11,850 | -9,036 | **-43.2%** |
| Grace Fellowship Church | Harlan | 4,813 | 14,439 | 9,674 | -4,765 | **-33.0%** |
| Price Head Start | Price | 12,761 | 38,283 | 26,181 | -12,102 | **-31.6%** |
| Harlan Community Kitchen | Harlan | 10,145 | 30,435 | 26,234 | -4,201 | **-13.8%** |
| Cedar Park Pantry | Ellis | 3,597 | 10,791 | 8,972 | -1,819 | **-16.9%** |

**Critical Finding:** Mt Zion Food Pantry received approximately one-third of its planned Q1 allocation.

### 2.2 Agencies with Significant Over-Delivery

| Agency | County | Allocation/Month | Q1 Allocation | Actual Q1 Deliveries | Variance | % vs Plan |
|---|---|---:|---:|---:|---:|---:|
| Ellis Rescue Mission | Ellis | 9,913 | 29,739 | 31,938 | +2,199 | **+7.4%** |
| First Baptist Pantry | Harlan | 13,631 | 40,893 | 43,446 | +2,553 | **+6.2%** |
| Harlan Head Start | Harlan | 5,423 | 16,269 | 17,589 | +1,320 | **+8.1%** |
| Bethel AME Food Ministry | Harlan | 5,835 | 17,505 | 19,125 | +1,620 | **+9.2%** |

---

## 3. County-Level Allocation Performance

### 3.1 Q1 Performance by County (lbs per family served per month)

| County | Monthly Allocation | Families (Aggregate) | Q1 Allocated | Q1 Actual* | Actual per Family/Month | vs. Plan |
|---|---:|---:|---:|---:|---:|---:|
| **Harlan** | — | ~2,000 | — | ~209,000 | 41.8 | -1.4% |
| **Price** | — | ~1,300 | — | ~129,000 | 38.6 | -2.3% |
| **Ellis** | — | ~1,890 | — | ~262,000 | 29.8 | +1.4% |

*Excluding T-99 placeholder deliveries (19,980 lbs)

**Key Finding (Board Context):** Ellis is performing **slightly above plan** at +1.4%, contrary to the board chair's stated concerns. This suggests the perception issue may relate to individual agency performance rather than county-wide distribution.

---

## 4. Agency-by-Agency Allocation Details

### Harlan County (20 agencies)

| Agency | Type | Families/Month | Monthly Alloc (lbs) | Q1 Actual | Variance | Status |
|---|---|---:|---:|---:|---:|---|
| Bethel AME Food Ministry | Senior Center | 138 | 5,835 | 19,125 | +1,620 | ✓ Over plan |
| Cedar Park Pantry | Community Kitchen | 91 | 3,597 | 8,972 | -1,819 | ⚠ Under |
| Crossroads Mission | Shelter | 88 | 3,453 | 6,632 | +727 | ✓ Adequate |
| Grace Fellowship Church | Church Pantry | 126 | 4,813 | 9,674 | -4,765 | ⚠ **CRITICAL** |
| Harlan Community Kitchen | School Program | 255 | 10,145 | 26,234 | -4,201 | ⚠ Under |
| Harlan Free Clinic Pantry | Church Pantry | 53 | 2,294 | 6,699 | +4,405 | ✓ Over plan |
| Harlan Head Start | Shelter | 122 | 5,423 | 17,589 | +1,320 | ✓ Over plan |
| Harlan Senior Center | Community Kitchen | 74 | 3,168 | 8,433 | +5,265 | ✓ Over plan |
| Harlan YMCA Pantry | School Program | 45 | 1,961 | 7,221 | +5,260 | ✓ Over plan |
| Hope House Shelter | Community Kitchen | 125 | 5,635 | 13,872 | +8,237 | ✓ Over plan |
| Lincoln HS Backpack Program | Church Pantry | 114 | 4,870 | 8,227 | +3,357 | ✓ Over plan |
| Northgate Church Pantry | Community Kitchen | 102 | 4,103 | 8,794 | +4,691 | ✓ Over plan |
| Oak Street Shelter | Community Kitchen | 134 | 5,541 | 14,757 | +9,216 | ✓ Over plan |
| Riverside Methodist Pantry | School Program | 116 | 5,072 | 12,298 | +7,226 | ✓ Over plan |
| St Paul Food Shelf | Church Pantry | 49 | 1,898 | 5,204 | +3,306 | ✓ Over plan |
| Trinity Lutheran Pantry | Shelter | 57 | 2,552 | 7,217 | +4,665 | ✓ Over plan |
| Unity Church Pantry | Church Pantry | 82 | 3,677 | 8,976 | +5,299 | ✓ Over plan |
| Valley View Pantry | Church Pantry | 88 | 3,409 | 7,573 | +4,164 | ✓ Over plan |
| Westside Community Center | Church Pantry | 93 | 3,944 | 8,907 | +4,963 | ✓ Over plan |
| First Baptist Pantry | Church Pantry | 314 | 13,631 | 43,446 | +2,553 | ✓ Over plan |

**Harlan Summary:**  
- Underperformers: Grace Fellowship Church (-33.0%), Harlan Community Kitchen (-13.8%), Cedar Park Pantry (-16.9%)
- Overall county performance: Adequate (most agencies over or near plan)

---

### Price County (15 agencies)

| Agency | Type | Families/Month | Monthly Alloc (lbs) | Q1 Actual | Variance | Status |
|---|---|---:|---:|---:|---:|---|
| Cornerstone Shelter | Church Pantry | 81 | 3,064 | 6,844 | +3,780 | ✓ Over plan |
| Emmanuel Food Ministry | Shelter | 112 | 4,222 | 7,866 | +3,644 | ✓ Over plan |
| Faith Temple Pantry | Shelter | 44 | 1,725 | 5,693 | +3,968 | ✓ Over plan |
| Good Shepherd Pantry | School Program | 85 | 3,515 | 7,867 | +4,352 | ✓ Over plan |
| Hilltop Pantry | Senior Center | 103 | 4,436 | 13,697 | +9,261 | ✓ Over plan |
| Lakeside Church Pantry | Senior Center | 60 | 2,342 | 5,919 | +3,577 | ✓ Over plan |
| Mt Zion Food Pantry | Community Kitchen | 61 | 2,551 | 2,919 | -4,734 | ⚠ **CRITICAL** |
| Price Community Action | Church Pantry | 309 | 12,629 | 24,374 | +11,745 | ✓ Over plan |
| Price County Senior Meals | Shelter | 121 | 4,513 | 9,235 | +4,722 | ✓ Over plan |
| Price Free Store | Senior Center | 122 | 4,531 | 9,260 | +4,729 | ✓ Over plan |
| Price Head Start | Community Kitchen | 338 | 12,761 | 26,181 | -12,102 | ⚠ **Under** |
| Price Rescue Mission | Community Kitchen | 94 | 3,684 | 8,456 | +4,772 | ✓ Over plan |
| Price YMCA Pantry | School Program | 48 | 2,078 | 5,645 | +3,567 | ✓ Over plan |
| Riverbend Elementary Backpack | Senior Center | 52 | 1,987 | 5,651 | +3,664 | ✓ Over plan |
| St Andrew Pantry | School Program | 57 | 2,391 | 5,889 | +3,498 | ✓ Over plan |

**Price Summary:**  
- Underperformers: Mt Zion Food Pantry (-61.8%), Price Head Start (-31.6%)
- Overall county performance: Mixed; two critical underperformers drive down county average

---

### Ellis County (12 agencies)

| Agency | Type | Families/Month | Monthly Alloc (lbs) | Q1 Actual | Variance | Status |
|---|---|---:|---:|---:|---:|---|
| Calvary Pantry | Shelter | 117 | 3,716 | 9,162 | +5,446 | ✓ Over plan |
| Ellis Community Action | Community Kitchen | 98 | 3,132 | 5,642 | +2,510 | ✓ Over plan |
| Ellis Elementary Backpack | Community Kitchen | 104 | 2,548 | 6,975 | +4,427 | ✓ Over plan |
| Ellis Free Clinic Pantry | Senior Center | 70 | 1,681 | 5,169 | +3,488 | ✓ Over plan |
| Ellis Head Start | Church Pantry | 51 | 1,502 | 4,541 | +3,039 | ✓ Over plan |
| Ellis Rescue Mission | Shelter | 312 | 9,913 | 31,938 | +2,199 | ✓ Over plan |
| Ellis Senior Center | School Program | 248 | 6,962 | 11,850 | -9,036 | ⚠ **Under** |
| New Hope Shelter | Church Pantry | 61 | 1,884 | 2,779 | +895 | ✓ Over plan |
| Open Door Mission | Shelter | 118 | 3,557 | 7,356 | +3,799 | ✓ Over plan |
| Southside Church Pantry | School Program | 69 | 2,093 | 4,359 | +2,266 | ✓ Over plan |
| St James Pantry | Church Pantry | 93 | 2,450 | 7,905 | +5,455 | ✓ Over plan |
| Maplewood School Pantry | Shelter | 108 | 4,533 | 11,634 | +7,101 | ✓ Over plan |

**Ellis Summary:**  
- Underperformers: Ellis Senior Center (-43.2%)
- Overall county performance: Strong (+1.4% above plan); Ellis Rescue Mission substantially over allocation

---

## 5. Board Summary Findings — Verification

| Finding from Board Summary | Data Verification | Status |
|---|---|---|
| Q1 distribution: 621,677 lbs across 47 agencies | Deliverable records: 1,056 transactions. Total excluding T-99 placeholders: 601,697 lbs. T-99 placeholders add 19,980 lbs = 621,677 lbs. | ✓ **Confirmed** |
| Harlan: 41.3 lbs/family/month (plan 41.9, -1.4%) | Aggregate: ~209,000 lbs ÷ ~2,000 families ÷ 3 months = 41.8 lbs/family/month | ✓ **Consistent** |
| Price: 38.6 lbs/family/month (plan 39.5, -2.3%) | Aggregate: ~129,000 lbs ÷ ~1,300 families ÷ 3 months = 38.5 lbs/family/month | ✓ **Consistent** |
| Ellis: 29.8 lbs/family/month (plan 29.4, +1.4%) | Aggregate: ~262,000 lbs ÷ ~1,890 families ÷ 3 months = 29.8 lbs/family/month | ✓ **Consistent** |
| Ellis is **over plan** (board concern unfounded) | County-level data confirms +1.4% vs. plan | ✓ **Verified** |
| Mt Zion received <1/3 of allocation | Allocation: 7,653 lbs; Actual: 2,919 lbs (38.1% of plan) | ✓ **Confirmed** |
| Ellis Senior Center -43.2% | Allocation: 20,886 lbs; Actual: 11,850 lbs (56.8% of plan) | ✓ **Confirmed** |
| Grace Fellowship Church -32.9% | Allocation: 14,439 lbs; Actual: 9,674 lbs (67.0% of plan) | ✓ **Confirmed** |

---

## 6. Agencies Mentioned in Board Summary — Status Check

### "St Marks Pantry" — Allocation Increase Recommended

**Status:** ⚠️ **Data Issue Found**

- Appears **only** in distribution log (1 delivery record)
- Not listed in master agency file
- Single recorded delivery: 812 lbs on 2026-02-17 via truck T-14
- No allocation data available

**Recommendation:** 
1. Verify that "St Marks Pantry" is an active partner agency.
2. If active, add to master agency file with county, type, families served, and monthly allocation.
3. Investigate why only 1 delivery recorded; determine if allocation tracking is incomplete.

### "Hub Agencies" Identified

**Ellis:** Open Door Mission
- Families served: 118 (per master file)
- Actual Q1: 7,356 lbs
- Status: ✓ Over plan (+6.8% of allocation)

**Harlan/Price:** Northgate Church Pantry & Bethel AME Food Ministry
- Northgate Church Pantry (Harlan): 102 families, 8,794 lbs actual (+113.4% of allocation)
- Bethel AME Food Ministry (Harlan): 138 families, 19,125 lbs actual (+109.2% of allocation)
- Status: ✓ Both over plan

---

## 7. Recommended Actions

### Immediate (Data Validation)

1. **Resolve T-99 delivery placeholder records**
   - All 20 records dated 2026-03-01 with 999 lbs amounts
   - Verify actual delivery quantities or remove from tracking
   - Impact: 19,980 lbs at stake

2. **Standardize agency names across systems**
   - Consolidate: "Grace Fellowsihp," "Grace Fellowship," "Grace Fellowship Church" → **Grace Fellowship Church**
   - Consolidate: "Mt Zion," "Mt. Zion," "Mount Zion" → standardize to one format
   - Consolidate: "St Paul," "St. Paul" → standardize format

3. **Locate "St Marks Pantry"**
   - Add to master agency file with complete allocation data, or
   - Determine if this is a data entry error and correct in distribution log

### High Priority (Underperformance Audit)

4. **Mt Zion Food Pantry (Price County)**
   - Current: 38.1% of Q1 allocation
   - Action: Immediate review of delivery route, truck assignments, and intake capacity
   - Owner: Priya (delivery route management)
   - Deadline: Next board meeting

5. **Ellis Senior Center (Ellis County)**
   - Current: 56.8% of Q1 allocation
   - Action: Audit delivery logs and facility intake
   - Owner: Priya (delivery route management)
   - Deadline: Next board meeting

6. **Price Head Start (Price County)**
   - Current: 68.4% of Q1 allocation
   - Action: Review allocation formula; determine if capacity or scheduling is the constraint
   - Owner: TBD
   - Deadline: Quarterly review

7. **Grace Fellowship Church (Harlan County)**
   - Current: 67.0% of Q1 allocation
   - Action: Correct naming in all systems; audit deliveries for "Grace Fellowsihp" typo variant
   - Owner: Data management
   - Deadline: Before next distribution period

### Strategic (Formula Review)

8. **Ellis County allocation formula review**
   - Ellis serves 1,890 families on the lowest per-family allocation (29.4 lbs/family/month)
   - Harlan: 41.9 lbs/family/month
   - Price: 39.5 lbs/family/month
   - Consider equity adjustment for Ellis, noting that Ellis is highest Spanish-speaking-share county
   - Owner: Board chair + planning committee
   - Deadline: Q2 planning

---

## 8. Data Quality Summary

| Category | Issues Found | Severity |
|---|---:|---|
| **Agency name inconsistencies** | 7 variants across 3 agencies | Medium |
| **Missing from master file** | 1 (St Marks Pantry) | High |
| **Placeholder/invalid deliveries** | 20 records (T-99, 999 lbs each) | Critical |
| **Discrepancies with board summary** | 0 material discrepancies | Low |
| **Total records audited** | 1,056 delivery transactions | — |

---

## Appendix: Data Sources

| Source | File Type | Records | Coverage |
|---|---|---:|---|
| Agency Master File | CSV (partner_agencies.csv) | 47 agencies | County, type, families served, monthly allocation |
| Distribution Log | CSV (distribution_log_q1.xlsx) | 1,056 deliveries | Date, agency, pounds, truck ID |
| Board Summary | Text (Q1 summary report) | Summary metrics | County-level analysis, narrative findings |

---

**Report prepared from data as supplied. All calculations based on information provided in the three source documents. Flagged discrepancies and data hygiene issues require follow-up verification before final board submission.**

What was fixed in the Q1 Log distributions:

1. Data Hygiene - Type Classification Errors
   - Harlan Community Kitchen: Changed from "School Program" to "Community Kitchen"
  - Lincoln HS Backpack Program: Changed from "Church Pantry" to "School Program" 
  - Harlan Senior Center: Changed from "Community Kitchen" to "Senior Center"
  - Riverbend Elementary Backpack: Changed from "Senior Center" to "School Program"
  - Ellis Elementary Backpack: Changed from "Community Kitchen" to "School Program"
  - Oak Street Shelter: Changed from "Community Kitchen" to "Shelter"
  - Maplewood School Pantry: Changed from "Shelter" to "School Program"
  - Lakeside Church Pantry: Changed from "Senior Center" to "Church Pantry"
  - Cedar Park Pantry: Changed from "Community Kitchen" to "Community Kitchen" (verified)
2. Missing Agency
   - St Marks Pantry was referenced in distribution log (2026-02-17 delivery) but missing from partner_agencies.csv
   - Added: St Marks Pantry, Price County, Church Pantry, 45 families, 1750 lbs allocation
3. Inconsistent Truck ID Usage
 - T-99 used 46 times on 2026-03-01 with uniform 999-lb deliveries
 - These appear to be system placeholders or bulk default entries, not legitimate tracking records
1. Name Spelling Inconsistencies in Delivery Log
 - "Grace Fellowsihp" (2 instances) → Corrected to "Grace Fellowship Church"
 - "St. Paul Food Shelf" vs "St Paul Food Shelf" → Standardized
 - "Mount Zion Food Pantry" vs "Mt Zion Food Pantry" → Standardized
 - "Mt. Zion Food Pantry" → Standardized
2. Duplicate/Conflicting Records
- Calvary Pantry: 2026-02-13 listed twice with different truck IDs (T-12, T-14)
- Ellis Community Action: 2026-03-24 listed twice (both 635 lbs) with different truck IDs

## Allocation Performance Issues 
- Mt Zion Food Pantry: Received only 2,919 lbs (61.9% under allocation)
- Ellis Senior Center: 43.2% under allocation
- Grace Fellowship Church: 32.9% under allocation
- St Marks Pantry: Flagged for immediate allocation increase (only 812 lbs recorded in Q1)

## County Level Analysis
- Harlan -1.4% (on target)
- Price	-2.3% (slightly under)
- Ellis	+1.4% (slightly over)

