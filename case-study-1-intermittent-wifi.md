# Case Study: Intermittent Wi-Fi Connection on Corporate Laptop

**Ticket:** #HD-2024-0147
**Category:** Network / Connectivity
**Priority:** Medium
**Channel:** Phone + Remote Access (AnyDesk)

## Reported Symptom
A user from the finance department reported that her laptop was dropping its Wi-Fi connection every 10–15 minutes, requiring a manual disconnect/reconnect to get back online. The issue started right after Windows Update automatically installed a new network driver.

## Information Gathered During Triage
- OS: Windows 11 Pro
- Network adapter: Intel Wi-Fi 6 AX201
- Issue is isolated to this one laptop; other devices on the same network work fine
- Wi-Fi signal shown as "strong" at the moment of each drop
- No recent changes to the router or ISP

## Diagnostic Hypotheses
1. Outdated or corrupted network driver following the automatic update
2. Power-saving setting shutting down the network adapter
3. Wi-Fi channel interference or overlap with nearby networks
4. Physical adapter fault (ruled out after testing)

## Troubleshooting Steps
1. Checked Device Manager and found a warning flag on the network adapter driver.
2. Opened the adapter's Power Management properties and found "Allow the computer to turn off this device to save power" enabled.
3. Unchecked that option and disabled aggressive power saving in the Windows power plan.
4. Ran `ipconfig /release` and `ipconfig /renew` to force a new IP assignment.
5. Updated the adapter driver directly from the manufacturer's site (Intel) instead of relying on Windows Update.
6. Monitored the connection for 45 minutes during a remote session to confirm stability.

## Root Cause
The driver automatically pushed by Windows Update had a known power-management bug that put the adapter to sleep even with active traffic, causing repeated disconnects.

## Final Solution
Updated the driver to the manufacturer's stable release and adjusted the adapter's power settings to prevent automatic shutdown.

## Resolution Time
55 minutes

## Lessons Learned / Prevention
Documented the issue in the internal knowledge base, recommending that adapter power settings be checked first in similar cases, before assuming a driver or hardware fault.
