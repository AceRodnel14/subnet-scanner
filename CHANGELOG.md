# Changelog

## 0.2.0 - 2026-11-09

- Merge requests show code checks and container vulnerability reports before changes are merged and publish scan metrics for dashboards.
- The scanner remembers the last scan and uses a refreshed interface. (MR !1)
- The scanner can now run without administrator access. Existing integrations must use the new scan URL, and scans are limited to IPv4 networks of 256 addresses or fewer. (MR !1)

## 0.1.0 - 2025-12-11

- Initial release of the web tool for finding devices on a local network.
