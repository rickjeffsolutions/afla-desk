# CHANGELOG

All notable changes to AflaDesk are documented here.

---

## [2.4.1] - 2026-05-14

- Fixed a regression from 2.4.0 where basis contract holds were not being released after a passing retest — growers were getting stuck in limbo and I was getting emails (#1337)
- Corrected the USDA grade calculation for corn lots with dual defect flags; the weighting logic was off when both stress cracks and broken kernels exceeded thresholds simultaneously
- Minor fixes

---

## [2.4.0] - 2026-03-28

- Alternative disposition routing now supports split-load scenarios — if only a portion of a load fails the ppb cutoff, AflaDesk can route the failing fraction to ethanol divert while the passing portion clears to the commercial bin (#892)
- Reworked the FDA audit trail export to include chain-of-custody timestamps at each handoff point; the old format was technically compliant but auditors kept asking follow-up questions and I got tired of it
- Added configurable hold thresholds per crop type so elevators running both corn and peanuts don't have to fight with the defaults every harvest season
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched lab result ingestion to handle the malformed XML that one specific NEOGEN instrument firmware version spits out on high-humidity days (#441); no idea why that's a weather-dependent bug but here we are
- Rejection notice PDF now correctly pulls the grower's preferred mailing address instead of defaulting to the elevator's own address, which was an embarrassing one to have out in the wild for as long as it was

---

## [2.3.0] - 2025-09-11

- Initial support for sample intake via barcode scanner at the probe station — intake clerks no longer have to walk back to the office terminal to log a new sample, which was always the first thing everyone complained about at every elevator
- Grower account flagging now propagates to the basis contract module automatically when a load is rejected; previously someone had to remember to do this manually and they did not always remember (#788)
- Tweaked the aflatoxin ppb threshold warning banners so they visually distinguish between an FDA action level breach and an internal elevator policy breach — these are different things and the old UI made it look like the same problem
- Performance improvements