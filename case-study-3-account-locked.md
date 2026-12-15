# Case Study: User Locked Out After Failed Login Attempts

**Ticket:** #HD-2024-0289
**Category:** Access & Accounts / Active Directory
**Priority:** High (user had no system access at start of shift)
**Channel:** Phone

## Reported Symptom
User reported being unable to log into their workstation or corporate email, receiving the message "This account has been temporarily locked due to too many incorrect login attempts."

## Information Gathered During Triage
- User confirmed recently changing their personal phone's password and suspected credential mix-up
- Last successful login: the previous day, with no issues
- No suspicious access attempts flagged by other security systems

## Diagnostic Hypotheses
1. Automatic account lockout policy triggered by multiple incorrect password attempts
2. Mobile device syncing email with an outdated password, generating repeated background attempts
3. Possible unauthorized access attempt (ruled out after log review)

## Troubleshooting Steps
1. Checked Active Directory Users and Computers and confirmed the account status was "Locked out."
2. Reviewed the domain controller's Event Viewer logs and found multiple login attempts originating from the user's own phone.
3. Confirmed with the user that the phone was still configured with the old password to sync corporate email.
4. Unlocked the account directly in Active Directory.
5. Instructed the user to update the saved password on their phone before attempting to log in on the workstation again.
6. Stayed on the phone call to confirm the successful login.

## Root Cause
The user's phone kept trying to sync email with the old password, triggering the automatic lockout policy after 5 consecutive failed attempts.

## Final Solution
Unlocked the account in Active Directory and updated the saved password on the user's mobile device.

## Resolution Time
20 minutes

## Lessons Learned / Prevention
This is a recurring pattern after password changes. Suggested the team add an automatic email reminder prompting users to update their password on all synced devices whenever their corporate password changes.
