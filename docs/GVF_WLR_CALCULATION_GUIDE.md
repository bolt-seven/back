# GVF and WLR Calculation Guide - Widget System

## Overview
This guide explains how GVF (Gas Volume Fraction) and WLR (Water Liquid Ratio) are calculated in the widget system using dynamic expressions loaded from the database, while maintaining the same recursive hierarchical approach as the device APIs.

## Formulas

### GVF (Gas Volume Fraction)
```
GVF = (GFR / (GFR + OFR + WFR)) * 100
```
Where:
- GFR = Gas Flow Rate
- OFR = Oil Flow Rate
- WFR = Water Flow Rate

### WLR (Water Liquid Ratio)
```
WLR = (WFR / (OFR + WFR)) * 100
```
Where:
- WFR = Water Flow Rate
- OFR = Oil Flow Rate

## Database Configuration

### Current device_data_mapping Table
The expressions are stored in the `device_data_mapping` table:

```sql
-- Check current GVF expression
SELECT variable_name, variable_tag, expression, unit
FROM device_data_mapping
WHERE variable_tag = 'GVF';

-- Check current WLR expression
SELECT variable_name, variable_tag, expression, unit
FROM device_data_mapping
WHERE variable_tag = 'WLR';
```

Expected expressions:
- GVF: `GFR / (GFR + OFR + WFR) * 100`
- WLR: `WFR / (WFR + OFR) * 100`

## Validation Queries

### 1. Validate Raw Device Data (1-minute intervals)

```sql
-- Check raw device data for a specific device at 1-minute intervals
SELECT
  created_at,
  serial_number,
  (data->>'GFR')::numeric AS gfr,
  (data->>'OFR')::numeric AS ofr,
  (data->>'WFR')::numeric AS wfr,
  (data->>'GVF')::numeric AS stored_gvf,
  (data->>'WLR')::numeric AS stored_wlr,
  -- Calculate GVF using formula
  CASE
    WHEN ((data->>'GFR')::numeric + (data->>'OFR')::numeric + (data->>'WFR')::numeric) > 0
    THEN ((data->>'GFR')::numeric / ((data->>'GFR')::numeric + (data->>'OFR')::numeric + (data->>'WFR')::numeric)) * 100
    ELSE 0
  END AS calculated_gvf,
  -- Calculate WLR using formula
  CASE
    WHEN ((data->>'OFR')::numeric + (data->>'WFR')::numeric) > 0
    THEN ((data->>'WFR')::numeric / ((data->>'OFR')::numeric + (data->>'WFR')::numeric)) * 100
    ELSE 0
  END AS calculated_wlr
FROM device_data
WHERE serial_number = 'MPFM-SHR-A1'  -- Replace with your device serial
  AND created_at >= NOW() - INTERVAL '1 hour'
ORDER BY created_at DESC
LIMIT 60;  -- Last 60 minutes
```

### 2. Validate Hierarchy Aggregation (1-minute intervals)

```sql
-- Validate hierarchy aggregation with GVF and WLR calculations
WITH RECURSIVE hierarchy_cte AS (
    SELECT id
    FROM hierarchy
    WHERE id = 22  -- Replace with your hierarchy_id
    UNION ALL
    SELECT h.id
    FROM hierarchy h
    JOIN hierarchy_cte c ON h.parent_id = c.id
),
device_data_minute AS (
    SELECT
      dd.serial_number as device_id,
      date_trunc('minute', dd.created_at) AS minute,
      AVG((dd.data->>'GFR')::numeric) AS avg_gfr,
      AVG((dd.data->>'OFR')::numeric) AS avg_ofr,
      AVG((dd.data->>'WFR')::numeric) AS avg_wfr
    FROM device_data dd
    JOIN device d ON d.serial_number = dd.serial_number
    WHERE d.hierarchy_id IN (SELECT id FROM hierarchy_cte)
      AND dd.created_at >= NOW() - INTERVAL '1 hour'
    GROUP BY dd.serial_number, date_trunc('minute', dd.created_at)
),
summed AS (
    SELECT
      minute,
      SUM(avg_gfr) AS total_gfr,
      SUM(avg_ofr) AS total_ofr,
      SUM(avg_wfr) AS total_wfr,
      COUNT(DISTINCT device_id) as device_count,
      -- Calculate GVF from summed values
      CASE
        WHEN (COALESCE(SUM(avg_gfr), 0) + COALESCE(SUM(avg_ofr), 0) + COALESCE(SUM(avg_wfr), 0)) > 0
        THEN (COALESCE(SUM(avg_gfr), 0) / (COALESCE(SUM(avg_gfr), 0) + COALESCE(SUM(avg_ofr), 0) + COALESCE(SUM(avg_wfr), 0))) * 100.0
        ELSE 0
      END AS calculated_gvf,
      -- Calculate WLR from summed values
      CASE
        WHEN (COALESCE(SUM(avg_ofr), 0) + COALESCE(SUM(avg_wfr), 0)) > 0
        THEN (COALESCE(SUM(avg_wfr), 0) / (COALESCE(SUM(avg_ofr), 0) + COALESCE(SUM(avg_wfr), 0))) * 100.0
        ELSE 0
      END AS calculated_wlr
    FROM device_data_minute
    GROUP BY minute
)
SELECT
  minute,
  total_gfr,
  total_ofr,
  total_wfr,
  calculated_gvf,
  calculated_wlr,
  device_count
FROM summed
ORDER BY minute DESC
LIMIT 60;
```

### 3. Test Widget Expression Builder Output

```sql
-- This simulates what the widget API generates when using expressions
WITH test_data AS (
  SELECT
    created_at,
    serial_number,
    -- This is what buildExpressionCase generates for GVF
    CASE WHEN (
      COALESCE((data->>'GFR')::numeric, 0) /
      (COALESCE((data->>'GFR')::numeric, 0) + COALESCE((data->>'OFR')::numeric, 0) + COALESCE((data->>'WFR')::numeric, 0)) * 100
    ) IS NOT NULL THEN (
      COALESCE((data->>'GFR')::numeric, 0) /
      (COALESCE((data->>'GFR')::numeric, 0) + COALESCE((data->>'OFR')::numeric, 0) + COALESCE((data->>'WFR')::numeric, 0)) * 100
    ) ELSE 0 END as widget_gvf,
    -- This is what buildExpressionCase generates for WLR
    CASE WHEN (
      COALESCE((data->>'WFR')::numeric, 0) /
      (COALESCE((data->>'WFR')::numeric, 0) + COALESCE((data->>'OFR')::numeric, 0)) * 100
    ) IS NOT NULL THEN (
      COALESCE((data->>'WFR')::numeric, 0) /
      (COALESCE((data->>'WFR')::numeric, 0) + COALESCE((data->>'OFR')::numeric, 0)) * 100
    ) ELSE 0 END as widget_wlr,
    -- Compare with manual calculation
    CASE
      WHEN ((data->>'GFR')::numeric + (data->>'OFR')::numeric + (data->>'WFR')::numeric) > 0
      THEN ((data->>'GFR')::numeric / ((data->>'GFR')::numeric + (data->>'OFR')::numeric + (data->>'WFR')::numeric)) * 100
      ELSE 0
    END AS manual_gvf,
    CASE
      WHEN ((data->>'OFR')::numeric + (data->>'WFR')::numeric) > 0
      THEN ((data->>'WFR')::numeric / ((data->>'OFR')::numeric + (data->>'WFR')::numeric)) * 100
      ELSE 0
    END AS manual_wlr
  FROM device_data
  WHERE serial_number = 'MPFM-SHR-A1'
    AND created_at >= NOW() - INTERVAL '10 minutes'
)
SELECT
  created_at,
  widget_gvf,
  manual_gvf,
  ABS(widget_gvf - manual_gvf) as gvf_difference,
  widget_wlr,
  manual_wlr,
  ABS(widget_wlr - manual_wlr) as wlr_difference
FROM test_data
ORDER BY created_at DESC
LIMIT 10;
```

## How Widget System Calculates GVF/WLR

### Step 1: Expression Loading
When a widget loads, it fetches the expression from `device_data_mapping`:

```javascript
// From routes/widgets.js
const mappingResult = await database.query(
  `SELECT variable_name, variable_tag, unit, data_type, expression
   FROM device_data_mapping
   WHERE id = $1 AND device_type_id = $2`,
  [s.propertyId, dataSourceConfig.deviceTypeId]
);
```

### Step 2: Expression Building
The expression is converted to SQL using `buildExpressionCase`:

```javascript
// From utils/expressionBuilder.js
// Input: "GFR / (GFR + OFR + WFR) * 100"
// Output: "CASE WHEN COALESCE((dd.data->>'GFR')::numeric, 0) / (COALESCE((dd.data->>'GFR')::numeric, 0) + COALESCE((dd.data->>'OFR')::numeric, 0) + COALESCE((dd.data->>'WFR')::numeric, 0)) * 100 IS NOT NULL THEN ... ELSE 0 END"
```

### Step 3: Hierarchy Aggregation
For hierarchy queries, the widget system:
1. Uses recursive CTE to find all child hierarchies
2. Joins with devices in those hierarchies
3. Calculates expressions per device per minute
4. Returns raw values (NOT pre-aggregated like Device API)

**KEY DIFFERENCE**: The widget API returns per-device values, while the Device API pre-aggregates across all devices in the hierarchy.

## Issue Analysis

### Problem with Current Widget Approach for GVF/WLR

The widget system currently applies the expression formula to INDIVIDUAL device data points:

```sql
-- Widget approach (INCORRECT for hierarchy aggregation)
SELECT (dd.data->>'GFR')::numeric / ((dd.data->>'GFR')::numeric + (dd.data->>'OFR')::numeric + (dd.data->>'WFR')::numeric) * 100 as gvf
FROM device_data dd
WHERE device_id IN (hierarchy_devices)
```

This gives you GVF per device, but NOT the total GVF for the hierarchy.

### Correct Approach (Like Device API)

For hierarchy-level GVF/WLR, you need to:
1. SUM all GFR, OFR, WFR values across all devices first
2. THEN apply the formula to the summed values

```sql
-- Device API approach (CORRECT for hierarchy aggregation)
SELECT
  CASE
    WHEN SUM(gfr) + SUM(ofr) + SUM(wfr) > 0
    THEN (SUM(gfr) / (SUM(gfr) + SUM(ofr) + SUM(wfr))) * 100
    ELSE 0
  END as total_gvf
FROM device_data
WHERE device_id IN (hierarchy_devices)
GROUP BY time_period
```

## Recommended Solution

### Option 1: Keep GVF/WLR as Calculated Fields (Not Stored Expressions)

For GVF and WLR, do NOT use the expression system. Instead, always calculate them from the base values (GFR, OFR, WFR) after aggregation.

Remove expression from device_data_mapping for GVF and WLR:

```sql
UPDATE device_data_mapping
SET expression = NULL
WHERE variable_tag IN ('GVF', 'WLR');
```

### Option 2: Create Special Handling for Ratio Expressions

Add a flag in device_data_mapping to mark expressions that should be calculated AFTER aggregation:

```sql
ALTER TABLE device_data_mapping
ADD COLUMN calculate_after_aggregation BOOLEAN DEFAULT FALSE;

UPDATE device_data_mapping
SET calculate_after_aggregation = TRUE
WHERE variable_tag IN ('GVF', 'WLR');
```

Then modify the widget query logic to handle these specially.

## Testing Checklist

- [ ] Verify GVF expression in device_data_mapping table
- [ ] Verify WLR expression in device_data_mapping table
- [ ] Run Query 1: Check raw device data matches formulas
- [ ] Run Query 2: Validate hierarchy aggregation for 1-minute intervals
- [ ] Run Query 3: Compare widget expression output vs manual calculation
- [ ] Test widget API endpoint with hierarchyId filter
- [ ] Compare widget API results with Device API results for same hierarchy
- [ ] Verify calculations match for 1h, 24h, 7d, 30d time ranges

## Quick Test Command

Run this to test the complete flow:

```sql
-- 1. Check expressions are stored correctly
SELECT variable_name, variable_tag, expression
FROM device_data_mapping
WHERE variable_tag IN ('GVF', 'WLR');

-- 2. Test calculation on actual data
SELECT
  date_trunc('minute', created_at) as minute,
  COUNT(*) as data_points,
  AVG((data->>'GFR')::numeric) as avg_gfr,
  AVG((data->>'OFR')::numeric) as avg_ofr,
  AVG((data->>'WFR')::numeric) as avg_wfr,
  CASE
    WHEN (AVG((data->>'GFR')::numeric) + AVG((data->>'OFR')::numeric) + AVG((data->>'WFR')::numeric)) > 0
    THEN (AVG((data->>'GFR')::numeric) / (AVG((data->>'GFR')::numeric) + AVG((data->>'OFR')::numeric) + AVG((data->>'WFR')::numeric))) * 100
    ELSE 0
  END as calculated_gvf
FROM device_data
WHERE serial_number = 'MPFM-SHR-A1'
  AND created_at >= NOW() - INTERVAL '10 minutes'
GROUP BY date_trunc('minute', created_at)
ORDER BY minute DESC;
```

## Conclusion

The key issue is that GVF and WLR are RATIO calculations that must be performed AFTER aggregating the base flow rates across multiple devices. The current widget expression system applies formulas to individual data points, which is incorrect for hierarchy-level calculations.

For accurate hierarchy-level GVF and WLR values, you must:
1. Aggregate GFR, OFR, WFR across all devices in the hierarchy
2. THEN calculate the ratios from the aggregated sums

This is exactly what the Device API does with its hard-coded SQL, and the widget system needs to implement the same approach for these specific calculated fields.
