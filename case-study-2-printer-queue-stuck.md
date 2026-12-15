# Case Study: Network Printer Not Printing (Stuck Print Queue)

**Ticket:** #HD-2024-0203
**Category:** Hardware / Peripherals
**Priority:** High (legal department deadline, contract closing)
**Channel:** Chat + Remote Access

## Reported Symptom
Three users from the same department reported that documents sent to the network printer (HP LaserJet M605) stayed "in queue" and never physically printed, even after restarting their computers.

## Information Gathered During Triage
- Affects multiple users, same printer, same time window
- Printer showed "Online" on its physical panel
- No explicit error shown in the Windows print queue
- Print server last rebooted: more than 60 days ago

## Diagnostic Hypotheses
1. Print Spooler service hung on the server
2. Corrupted driver causing a "phantom" job blocking the queue
3. Network communication failure between server and printer
4. Physical printer fault (ruled out — panel showed no error)

## Troubleshooting Steps
1. Remotely accessed the print server and opened Windows Services.
2. Found that the "Print Spooler" service was running but unresponsive to new commands.
3. Stopped the service, navigated to `C:\Windows\System32\spool\PRINTERS`, and manually deleted the stuck job files.
4. Restarted the Print Spooler service.
5. Printed a test page directly from the server — success.
6. Asked the three users to resend their documents — all printed normally.
7. Set up a weekly automatic restart of the Print Spooler service via Task Scheduler to prevent recurrence.

## Root Cause
A corrupted print job (a large file with a high-resolution image) hung the Print Spooler service, blocking every subsequent job in the shared queue.

## Final Solution
Restarted the Print Spooler service after manually clearing the stuck job, plus an automated preventive restart routine.

## Resolution Time
35 minutes

## Lessons Learned / Prevention
Added a knowledge base article with the "stuck queue cleanup" procedure so other technicians on the team can resolve similar cases without escalating.
