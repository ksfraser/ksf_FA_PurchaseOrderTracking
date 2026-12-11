# UT-PO-001-002-001: FillRateDTO Calculation

@BABOK Related: UT-PO-001-002-001, UC-PO-001, BR-PO-001, FR-PO-001-002

## Version
1.0.0

## Author
KSF Development Team

## Created
2026-09-04

## Status
Approved

## Unit Test

## UT-PO-001-002-001: FillRateDTO Calculation

### Class Under Test
`Ksfraser\FrontAccounting\PurchaseOrderTracking\FillRateDTO`

### Method
`recalculateFillRate()`

### Test Case
Verify fill rate calculation for partial fulfillment.

### Test Data
```php
ordered_qty = 100.0
received_qty = 75.0
```

### Expected Result
- Fill rate = 75.0%
- Shortfall = 25.0
- Fully fulfilled = false

### Related FR
FR-PO-001-002

## Relationships

**Parent:** `ksf_FA_PurchaseOrderTracking/ProjectDcs/UC/UC-PO-001-track-lead-time.md`
**Requirements covered:** BR-PO-001, FR-PO-001-002
**Tests:** _none_
