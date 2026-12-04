# ASTHRA — verification and contribution guide

This is a QGroundControl-derived engineering project. The upstream project retains its original attribution and licences.

## Review the custom work
Start with the ASTHRA UI under src/UI/ASTHRA, the fleet test under tools/tests/test_asthra_fleet.py, and compare relevant communications and vehicle-management changes against the upstream baseline. Record actual commit links and contributor names before claiming authorship.

## Reproduction
Follow the root README to build the software and run the fleet logic tests. Record OS, Qt version, source commit and test output.

## Evidence to collect
| Scenario | Evidence | Status |
|---|---|---|
| Invalid area allocations | Test output | Not measured here |
| Duplicate vehicle identifiers | Test output | Not measured here |
| Operator interface | Screen recording | Not measured here |
| Loss of simulated connection | Simulation logs | Not measured here |

Keep testing in a simulator or a controlled bench environment. Do not treat this checklist as flight certification. Publish only approved recordings with sensitive data removed.
