# Lab 03 — Device Configuration Profiles

> Setting a startup page in Microsoft Edge and checking Delivery Optimization on a Windows 11 PC.

## What is this project?

I used Microsoft Intune to set up two configuration profiles and checked that both applied to my Windows 11 PC.

The first profile set Microsoft Edge to open Microsoft Learn on startup. I reopened Edge and checked `edge://policy` to see which settings were in effect.

The second configured Delivery Optimization so PCs on the same network could share parts of Windows updates. I used PowerShell to confirm the PC was set to LAN mode.

## The Architecture

```
                         Microsoft Intune
                       /                  \
             Settings Catalog         Delivery Optimization
              Edge startup               Download mode
                    ↓                          ↓
              edge://policy            PowerShell + registry
```

## What I Used

- **Intune** — Settings Catalog and the Delivery Optimization template
- **Entra ID** — dynamic Windows device group
- **Windows 11** — Edge, PowerShell and PolicyManager

---

## Part 1 — Setting the Edge startup page

I opened the Settings Catalog and searched for the Edge startup settings. There were user and device versions of the same settings. I picked the device versions because I was configuring the PC.

**What I configured**

| Setting | Value |
| --- | --- |
| Action to take on Microsoft Edge startup | Open a list of URLs |
| Sites to open when the browser starts | [Microsoft Learn — Endpoint Administrator](https://learn.microsoft.com/credentials/certifications/modern-desktop/) |

I needed both settings. The first told Edge what to do when it started and the second supplied the page to open.

---

## Part 2 — Checking the result in Edge

I synced the PC, checked the policy status in Intune and reopened the browser.

### Microsoft Learn opening on startup

![Microsoft Learn opening on startup](screenshots/04-edge-opens-learn-page.png)

Edge opened the certification page. I went into **Settings → Start, home and new tabs** to check whether the startup choice was managed.

### The managed startup page in Edge settings

![The managed startup page in Edge settings](screenshots/05-edge-settings-managed-by-org.png)

The setting was greyed out. To find the exact policy behind it, I opened `edge://policy`.

### The two startup policies applied to the device

![The two startup policies applied to the device](screenshots/06-edge-policy-mandatory-device.png)

| Policy | Value | Level | Status |
| --- | --- | --- | --- |
| RestoreOnStartup | 4 | Mandatory | OK |
| RestoreOnStartupURLs | Microsoft Learn URL | Mandatory | OK |

Both entries showed **Device** under **Applies To**. That confirmed the scope I'd chosen in the Settings Catalog.

---

## Part 3 — Setting up Delivery Optimization

I went back to **Devices → Configuration** and opened the Delivery Optimization template.

### Delivery Optimization settings before choosing a mode

![Delivery Optimization settings before choosing a mode](screenshots/08-delivery-optimization-settings.png)

I was interested in whether PCs on the same network could share downloads. I opened **DO Download Mode** to compare the available options.

### Download modes available in the template

![Download modes available in the template](screenshots/09-delivery-optimization-download-modes.png)

I chose **HTTP blended with peering behind the same NAT** and included `dyn-win` in the assignment. The group contained two devices at the time.

---

## Part 4 — Checking the download mode locally

I opened PowerShell on the lab PC and ran the following command.

```powershell
Get-DeliveryOptimizationPerfSnap | Select-Object DownloadMode
```

### PowerShell returning Lan

![PowerShell returning Lan](screenshots/11-do-perfsnap-lan.png)

I also checked the numeric value Windows had stored for the policy.

```powershell
$path = 'HKLM:\SOFTWARE\Microsoft\PolicyManager\current\device\DeliveryOptimization'
Get-ItemProperty $path | Select-Object DODownloadMode
```

### Comparing DownloadMode with DODownloadMode on the same PC

![Comparing DownloadMode with DODownloadMode on the same PC](screenshots/12-do-registry-policymanager-1.png)

PowerShell showed `Lan` and PolicyManager showed `1`. Both checks agreed with the mode I chose in Intune.

---

## What I Learned

Edge gave me a visible result straight away. For Delivery Optimization I had to go looking for the setting. To find out how much traffic the PCs actually shared, I'd need to run a download and check the peer transfer figures.

---

[All labs](../) · [All screenshots](screenshots/) · [Next lab — Windows Update Rings](../Lab-04-Windows-Updates/)
