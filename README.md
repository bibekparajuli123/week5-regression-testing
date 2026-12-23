# Week 5: Regression Testing Analysis and Documentation

**Author:** Bibek Parajuli, QA Test Intern
**Date:** December 23, 2026

Regression testing of the Login & Checkout module of ShopEase, a sample e-commerce web app, after three bug fixes.

This is a training exercise. The app, fixes, results and defects are hypothetical.

## Scope

- **In scope:** login, session, cart, coupons, checkout, payment, order history
- **Out of scope:** product search, reviews, admin panel, performance testing, mobile apps
- **Fixes tested:** FIX-01 (session refresh, BUG-012), FIX-02 (duplicate orders, BUG-013), FIX-03 (coupon rounding, BUG-014)

## Results

| Metric | Week 4 | Week 5 |
|---|---|---|
| Tests planned | 18 | 18 |
| Tests executed | 18 | 17 |
| Passed | 15 (83.3%) | 14 (77.8%) |
| Failed | 3 (16.7%) | 3 (16.7%) |
| Blocked | 0 (0.0%) | 1 (5.6%) |
| Pass rate of executed tests | 83.3% | 82.4% |

## Folder structure

```
.
├── README.md
├── docs/
│   └── Week5_Regression_Testing_Report.docx
├── test-cases/
│   └── regression_test_suite.csv
└── bug-reports/
    └── defect_log.md
```

## Key findings

- The three original bugs (BUG-012, BUG-013, BUG-014) are fixed.
- BUG-015 (Critical): account pages still open after logout.
- BUG-016 (High): discount stays after the cart drops below the coupon minimum.
- BUG-017 (High): Place Order stays disabled after a declined card.
- TC-04 (password reset) was blocked because the staging mail server was down.

## Release verdict: NO-GO

Fix BUG-015, BUG-017 and BUG-016, run TC-04, then repeat all 18 tests before a new release decision.
