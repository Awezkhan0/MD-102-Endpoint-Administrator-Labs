# Lab 05 — Endpoint Security & Device Clean-up

> Checking Defender quarantine settings in PowerShell, tracing a security intelligence update and reviewing stale device records.

## What is this project?

I wanted to find out whether a Defender setting I'd configured in Intune was actually in use on my Windows PC. I also looked at how I could check when Defender picked up a new security intelligence version.

## The Architecture

```
Intune
  ├── Antivirus policy  →  Windows Defender  →  Get-MpPreference
  ├── Device actions    →  Signature update  →  Defender event log
  └── Device clean-up   →  Last check-in     →  90-day threshold
```

## What I Used

- **Intune** — Endpoint security, device actions and device clean-up rules
- **Microsoft Defender Antivirus** on a Windows 11 virtual machine
- **PowerShell** — Defender preferences, computer status and event logs

---

## Part 1 — Creating the antivirus policy

### Antivirus overview before creating the policy

![Antivirus overview before creating the policy](screenshots/01-antivirus-summary.png)

I opened **Endpoint security → Antivirus → Create Policy** and checked the available platforms.

### Choosing the Windows platform

![Choosing the Windows platform](screenshots/02-av-platforms-no-ios-android.png)

### Microsoft Defender Antivirus in the Windows profile list

![Microsoft Defender Antivirus in the Windows profile list](screenshots/03-windows-av-profiles.png)

I picked **Microsoft Defender Antivirus** and called the policy `es-av-quarantine`. I wanted one setting I could easily compare on the client, so I chose the retention period for quarantined items.

### Naming the policy and recording the 14-day retention period

![Naming the policy and recording the 14-day retention period](screenshots/04-es-av-quarantine-basics.png)

I set **Days to Retain Cleaned Malware** to **14**.

---

## Part 2 — Verifying the retention period

On the Windows PC I opened PowerShell and checked the corresponding Defender preference.

```powershell
Get-MpPreference | Select-Object QuarantinePurgeItemsAfterDelay
```

### QuarantinePurgeItemsAfterDelay on the Windows PC

![QuarantinePurgeItemsAfterDelay on the Windows PC](screenshots/06-get-mppreference-purge-14.png)

The command returned **14**. This matched the value I'd entered in Intune.

---

## Part 3 — Checking a Defender update

### Update Defender intelligence in the device actions menu

![Update Defender intelligence in the device actions menu](screenshots/07-device-secure-menu-defender-actions.png)

I opened the **Secure** menu on the device in Intune. On the PC I checked the current version and timestamp with PowerShell.

```powershell
Get-MpComputerStatus |
    Select-Object AntivirusSignatureVersion, AntivirusSignatureLastUpdated
```

### The signature version and last updated time

![The signature version and last updated time](screenshots/08-signature-lastupdated-is-release-time.png)

I wanted to see the version the machine had moved from as well. I checked Event ID 2000 in the Defender Operational log.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Windows Defender/Operational'
    Id = 2000
} -MaxEvents 10 | Format-List TimeCreated, Message
```

### Comparing the timestamps and messages on consecutive events

![Comparing the timestamps and messages on consecutive events](screenshots/09-event-2000-two-per-update.png)

### Version change recorded in the Defender log

![Version change recorded in the Defender log](screenshots/10-event-2000-update-261-to-269.png)

| Field | Security intelligence version |
| --- | --- |
| Previous | 1.463.261.0 |
| Current | 1.463.269.0 |

Two entries showed the same change. Counting the events would have made one version change look like two updates.

---

## Part 4 — Reviewing the device clean-up rule

I opened **Devices → Device clean-up rules** to see how Intune handles devices that stop checking in.

### Device clean-up rules before adding a rule

![Device clean-up rules before adding a rule](screenshots/11-device-cleanup-rules-page.png)

### Reviewing the platform choices for a macOS clean-up rule

![Reviewing the platform choices for a macOS clean-up rule](screenshots/12-cleanup-rule-platforms.png)

I used a macOS example and entered 90 days as the inactivity threshold.

### The 90-day threshold and preview option

![The 90-day threshold and preview option](screenshots/13-cleanup-90-days-warning.png)

The warning explained that the rule would continue removing inactive records after the first run. I'd use **Preview affected devices** before saving it. This is where I stopped the clean-up exercise.

---

## What I Learned

The PowerShell checks gave me two useful pieces of evidence. I could confirm the retention period on the PC and identify the exact version change behind the two Defender events.

---

[All labs](../) · [All screenshots](screenshots/) · [Next lab — Application Deployment & App Protection](../Lab-06-Apps-and-App-Protection/)
