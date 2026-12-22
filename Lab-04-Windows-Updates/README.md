# Lab 04 — Windows Update Rings

> Setting deadlines for a pilot group, checking the policies on Windows and pausing quality updates independently.

## What is this project?

I created a pilot ring for the two Windows devices in my lab. I wanted to give feature updates a longer deadline than quality updates and see what happened when I paused just one type of update.

## The Architecture

```
🖥️ dyn-win  →  ring-pilot  →  Windows Update
                               ├── Quality updates   7 days
                               └── Feature updates  14 days
```

## What I Used

- **Intune** — update rings, feature updates and expedited quality updates
- **Windows 11** — Configured update policies
- **Windows health monitoring** — reporting scope

---

## Part 1 — Creating the pilot ring

I opened **Devices → Windows updates** and created an update ring called `ring-pilot`.

### Starting settings for a new Windows update ring

![Starting settings for a new Windows update ring](screenshots/01-ring-settings-default-ranges.png)

I left both deferrals at zero. For this test I wanted the updates offered straight away, with different deadlines once they were available.

### Setting the deadlines and restart grace period

![Setting the deadlines and restart grace period](screenshots/02-ring-settings-deadlines-14-7-grace-2.png)

| Setting | Pilot value |
| --- | --- |
| Quality update deadline | 7 days |
| Feature update deadline | 14 days |
| Grace period | 2 days |
| Active hours | 8 am to 5 pm |
| Automatic reboot before deadline | No |

### Allowing users to pause and check for updates

![Allowing users to pause and check for updates](screenshots/03-user-pause-and-check-options.png)

I left both options enabled so I could also check the controls available to someone using the PC.

### Reviewing the assignment to dyn-win

![Reviewing the assignment to dyn-win](screenshots/04-ring-pilot-review.png)

The assignment showed two devices and no users, which matched the device group I'd created in Lab 01.

---

## Part 2 — Checking what reached the PC

I went to **Windows Update → Advanced options → Configured update policies** on the PC. The policy source and values were the two things I wanted to compare with Intune.

### Update settings reported by Windows

![Update settings reported by Windows](screenshots/08-configured-update-policies-on-device.png)

The quality deadline showed seven days and the feature deadline showed 14. Windows listed **Mobile Device Management** as the source. I could also see the zero-day deferrals alongside those deadlines.

---

## Part 3 — Pausing quality updates

I selected the pilot ring and paused quality updates. I then went back to the overview to check the feature update status.

### Quality updates paused with 35 days remaining

![Quality updates paused with 35 days remaining](screenshots/05-quality-paused-35-days.png)

**Feature** still showed **Running**. The pause only affected quality updates. Further down, the check-in report showed one error and zero successful results. I could verify the settings on my PC, but the ring report still needed investigation.

---

## Part 4 — Targeting a particular release

### Selecting Windows 11 version 25H2

![Selecting Windows 11 version 25H2](screenshots/09-feature-update-win11-25h2.png)

I opened the feature update deployment wizard and chose Windows 11 25H2. This let me specify the release separately from the deadlines in the pilot ring.

The wizard mentioned Windows health monitoring for detailed reporting, so I checked the options in the configuration template.

### Enabling Windows health monitoring

![Enabling Windows health monitoring](screenshots/13-health-monitoring-scope.png)

### Checking the scope available in the lab tenant

![Checking the scope available in the lab tenant](screenshots/14-scope-only-endpoint-analytics.png)

The only scope I could see in the list was **Endpoint analytics**. I didn't have a Windows Update option to select on that screen.

---

## Part 5 — Reviewing an expedited update

### Choosing a security update and restart window

![Choosing a security update and restart window](screenshots/15-expedite-policy-2026-11-b.png)

I looked at the expedite policy for the November 2026 security update. The setting I paid attention to was the number of days before a required restart would be enforced.

### Approval and hotpatch options in the quality update policy

![Approval and hotpatch options in the quality update policy](screenshots/16-quality-update-policy-hotpatch.png)

I also checked the separate quality update policy. It showed approval choices for monthly and out-of-band updates alongside the hotpatch option. These last two screens document the options I reviewed. I didn't run a hotpatch deployment.

---

## What I Learned

The ring overview answered my question about pausing updates. Windows Settings showed me which policies had reached the PC. I'd use both views when investigating the outstanding check-in error.

---

[All labs](../) · [All screenshots](screenshots/) · [Next lab — Endpoint Security & Device Clean-up](../Lab-05-Endpoint-Security-and-Cleanup/)
