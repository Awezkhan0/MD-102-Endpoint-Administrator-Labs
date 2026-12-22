# Lab 03 · Windows configuration profiles

I wanted a setting I could check as soon as I opened the app. I used the Intune Settings Catalog to make Edge open the Microsoft Learn page for the Endpoint Administrator certification.

## Checking Edge

I chose the device settings for the startup action and URL list. After syncing the PC, I reopened Edge and saw the Learn page. I then opened `edge://policy` to find out exactly what Windows had applied.

![Edge policy page showing RestoreOnStartup and RestoreOnStartupURLs with OK status](screenshots/06-edge-policy-mandatory-device.png)

Both `RestoreOnStartup` and `RestoreOnStartupURLs` showed **Device**, **Mandatory** and **OK**. That gave me a better check than simply seeing the page open, since a user could have set the same startup page manually.

## Checking Delivery Optimization

I also assigned a Delivery Optimization profile to `dyn-win`. I checked the download mode on the PC.

```powershell
Get-DeliveryOptimizationPerfSnap | Select-Object DownloadMode
```

PowerShell returned `Lan`, and the PolicyManager value for `DODownloadMode` was `1`. I could verify the download mode from both places. Measuring how much data came from peers would need a separate download test.

---

[All labs](../) · [Screenshots](screenshots/) · [Next lab: Windows Update rings](../Lab-04-Windows-Updates/)
