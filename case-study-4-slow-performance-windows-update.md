# Case Study: Severe Slowdown After Windows Update

**Ticket:** #HD-2024-0356
**Category:** Performance / Operating System
**Priority:** Medium
**Channel:** Remote Access (TeamViewer)

## Reported Symptom
User reported that after an overnight automatic Windows update, their laptop became extremely slow, freezing when opening any program and taking over 5 minutes to fully boot.

## Information Gathered During Triage
- Update installed: Windows 11 cumulative update, the previous night
- Idle CPU usage: consistently above 90%
- Disk: mechanical HDD (not SSD), showing 100% usage in Task Manager
- No new software installation reported by the user

## Diagnostic Hypotheses
1. Post-update optimization process (indexing, file compaction) still running in the background
2. Update incompatible with older hardware (mechanical HDD)
3. Malware or unauthorized process consuming resources (checked and ruled out)
4. Genuine update installation failure

## Troubleshooting Steps
1. Opened Task Manager and found that the "Memory Compression" process and the Windows Search indexing service were consuming most of the CPU and disk resources.
2. Checked Event Viewer and confirmed the update had disabled indexing during installation, so the system was rebuilding the search index from scratch.
3. Temporarily paused the "Windows Search" service to confirm the slowdown was directly tied to it.
4. Since the laptop uses a mechanical HDD, instructed the user to leave the machine powered on and plugged in overnight to let the reindexing process finish without impacting daytime use.
5. The next day, confirmed via remote access that CPU and disk usage had returned to normal.
6. Recommended replacing the mechanical HDD with an SSD as a long-term fix, logged as a hardware upgrade request.

## Root Cause
The Windows update rebuilt the search index from scratch, and the combination of that heavy process with a slow mechanical hard drive pushed resource usage near its limit for several hours.

## Final Solution
Reindexing process completed without any destructive intervention; hardware upgrade recommendation logged to address the underlying structural cause.

## Resolution Time
Diagnosis in 25 minutes; full resolution in 24 hours (background processing time)

## Lessons Learned / Prevention
Before reinstalling the OS or rolling back updates, it's worth checking Task Manager first to see if the slowdown is caused by a temporary Windows process — avoiding unnecessary and more time-consuming actions.
