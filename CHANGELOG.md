# Changelog

## 0.4.1 - 2027-01-02

- Refined the **App icon** picker in Appearance with a cleaner rounded preview box and icon-labelled upload and reset buttons.

## 0.4.0 - 2026-12-31

- Replaced the accent hue slider in Appearance with a paired light and dark teal hex palette, curated hex colour swatches, and a custom `#RRGGBB` colour picker.
- Added a domain-wide `Default` appearance mode alongside per-app `Light`, `Dark`, and `Auto` overrides so homelab deployments can set a shared default mode at the reverse proxy while letting this app stay pinned locally.
- Added the app version (`subnet-scanner v0.4.0`) at the bottom of the upper-right Menu dropdown.

## 0.3.1 - 2026-12-29

- Security update: updated networking dependencies and the container runtime base image to resolve known denial-of-service vulnerabilities and refresh root certificates and timezone data.

## 0.3.0 - 2026-12-21

- Added a custom SVG icon option in the Appearance panel to change the in-page logo and browser tab icon, saved in your browser with a one-click reset back to the default or configured server icon.

## 0.2.0 - 2026-11-09

- Merge requests show code checks and container vulnerability reports before changes are merged and publish scan metrics for dashboards.
- The scanner remembers the last scan and uses a refreshed interface. (MR !1)
- The scanner can now run without administrator access. Existing integrations must use the new scan URL, and scans are limited to IPv4 networks of 256 addresses or fewer. (MR !1)

## 0.1.0 - 2025-12-11

- Initial release of the web tool for finding devices on a local network.
