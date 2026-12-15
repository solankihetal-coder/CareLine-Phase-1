# Hospital Register Analysis

## 1. Project Overview

This study analyses hospital appointment booking records to understand booking patterns, appointment statuses, clinic-wise bookings, and booking methods.

**Dataset Details:**
- Total booking records: 9,248
- Date range: 19 October – 14 November 2026
- Working days: 24
- Total weeks: 4

## 2. Data Preparation

The original data columns (A to N) were kept unchanged.

Three additional columns were created:

| Column | Name | Purpose |
|---|---|---|
| O | Week_No | Groups bookings by week |
| P | Clinic_Clean | Standardises clinic names |
| Q | Status_Clean | Identifies blank statuses |

## 3. Formulas Used

### Week_No
```excel
=INT((A2-Start_Date)/7)+1
```
Groups booking records into weekly periods.

### Clinic_Clean
```excel
=IFERROR(VLOOKUP(B2,Clinic_Map,2,FALSE),"CHECK")
```
Maps different clinic spellings to standard clinic names.

### Status_Clean
```excel
=IF(M2="","BLANK",M2)
```
Identifies empty appointment status values.

### Weekly Booking Count
```excel
=COUNTIFS(Week_No,A9)
```

### Weekly Status Count
```excel
=COUNTIFS(Week_No,A9,Status_Clean,C$6)
```

### No-Show Percentage
```excel
=D9/B9
```

### Seen Percentage
```excel
=C9/B9
```

## 4. Analysis Method

The following calculations were performed:

1. Week-wise total bookings.
2. Week-wise Seen, No Show, Cancelled and Blank records.
3. Seen and No Show percentages.
4. Clinic-wise booking counts.
5. Booking-mode-wise counts.

## 5. Findings from Raw Data

- 337 records have an empty STATUS value.
- Eight clinic spellings were mapped to three standard clinic names.
- Some column headers and remarks appeared damaged.
- Booking times were stored in mixed formats.
- Original data was preserved without correcting uncertain values.

## 6. Data Verification

A CHECK block was used to verify clinic mapping and calculated totals.

Expected verification:
- CHECK cells = 0
- MATCH? cells = OK

## 7. Important Notes

- Blank statuses were counted separately.
- No missing status was assumed to mean Seen or No Show.
- Sunday was excluded from the working-day schedule.
- Time formats were not changed because time-based calculations were not required.

## 8. Deliverables

- Original hospital register data.
- Excel calculation workbook.
- Formula-based weekly and clinic-wise summaries.
- Register analysis documentation.
