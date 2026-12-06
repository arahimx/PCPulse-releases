# PCPulse Privacy Policy

_Last updated: 6 December 2026. Publisher: Arahimx._

PCPulse is a Windows app that monitors and cleans your PC. **It has no accounts, no ads and no analytics, and it does not send your files, hardware details or usage to the publisher or to anyone else.**

## What PCPulse reads on your PC
To do its job PCPulse reads, locally and only while it runs: running processes, CPU/memory/disk/network usage, hardware details (processor, graphics, memory, storage, battery, motherboard), folder sizes and file lists in locations you ask it to scan or clean, and the list of your network adapters. This information is shown to you in the app and is **not transmitted anywhere**.

## What PCPulse stores
Small files in `%LocalAppData%\PCPulse` on your PC: `settings.json` (your preferences), `history.json` (a log of cleanups and space freed) and `autoclean.log` (only if you enable the schedule). If you enable scheduled auto-clean, a Windows scheduled task is created; it is removed on uninstall. To delete everything, uninstall PCPulse and delete that folder (**Settings > Open Data Folder** opens it).

## Network connections
PCPulse makes only these connections:
- **Update check and download.** Contacts GitHub (`api.github.com`, `github.com`) to see whether a newer version of PCPulse exists, and downloads the installer if you choose to update. GitHub sees your IP address as for any web request, as described in the [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). The quiet check at startup can be turned off in **Update**.
- **Latency measurement.** While the Network page or the latency tile of the desktop widget is shown, PCPulse sends small ICMP "ping" packets to the public address `1.1.1.1` (Cloudflare) to measure response time. No data about you is included.

## What we do not do
We do not collect personal information, sell or share data, use advertising or tracking identifiers, or contact you. PCPulse is not directed at children and collects nothing from them.

## Deleting files
PCPulse only deletes files in the categories you select, and tells you what it will remove before you confirm.

## Changes
If this policy changes, the new version is published at <https://github.com/arahimx/PCPulse-releases/blob/main/PRIVACY.md> with a new date.

## Contact
Questions: open an issue at <https://github.com/arahimx/PCPulse-releases/issues>.
