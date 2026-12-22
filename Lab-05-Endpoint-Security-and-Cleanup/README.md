# Lab 05 · Defender and device clean-up

I set a 14-day quarantine retention period in an Intune antivirus policy. To see whether it reached the PC, I checked the local Defender preference.

```powershell
Get-MpPreference | Select-Object QuarantinePurgeItemsAfterDelay
```

The PC returned **14**, matching the policy.

## Checking a security intelligence update

I compared the signature version from `Get-MpComputerStatus` with Event ID 2000 in the Defender Operational log.

![Defender event 2000 showing the previous and current security intelligence versions](screenshots/10-event-2000-update-261-to-269.png)

The log showed a change from `1.463.261.0` to `1.463.269.0`. I saw two entries with the same previous and current versions. Counting the events alone would have made that look like two separate upgrades.

## Reviewing inactive devices

I tried a 90-day threshold in the Intune device clean-up wizard. The warning caught my eye because the rule would keep removing inactive records after the first run.

![Intune clean-up rule with a 90-day threshold and a preview option](screenshots/13-cleanup-90-days-warning.png)

Before saving a rule like this, I’d use **Preview affected devices** to check which records would disappear from Intune.

---

[All labs](../) · [Screenshots](screenshots/) · [Next lab: App deployment and protection](../Lab-06-Apps-and-App-Protection/)
