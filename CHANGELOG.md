# Changelog

## Unreleased

- Start both HA VMs as soon as the Cato provider has assigned their serials. The secondary vSocket retries registration while the primary comes online.

- Require Cato provider 2.1.0 or later in the 2.x series and assign both vSocket serials through the provider at site creation.
- Support Cloud Router HA mode for new deployments and reuse assigned serials when upgrading an existing HA site.
- Carry forward the NCC MVP single-vSocket option, GCP region lookup, and LAN VPC outputs. Reject in-place changes between single-vSocket and HA modes.

## 0.0.8 (2026-06-30)

### Changed
- Updated Cato provider requirement to >= 0.0.88

## 0.0.7 (2026-05-07)

### Fixes
- Replaced dynamic `cato_siteLocation` data source lookup with a hardcoded `region_to_site_location` mapping
- Mapping covers all major GCP regions across North America, Canada, Europe, Asia Pacific (including Australia and India), Middle East, Africa, and South America
- Removed `site_location_debug` output; replaced with `site_location` output exposing the resolved location

## 0.0.6 (2026-02-18)

### Features
- Reverted to provider version 0.0.57 to address local_ip and gateway api param issue in state

## 0.0.5 (2025-11-04)

### Features
- Added EA verbiage

## 0.0.3 (2025-10-15)

### Features
- Updated flaotingip param referenced in underlying API to loadbalancerIp

## 0.0.2 (2025-09-25)

### Features
- Initial commit 
