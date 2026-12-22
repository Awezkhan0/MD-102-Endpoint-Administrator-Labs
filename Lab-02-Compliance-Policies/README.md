# Lab 02 · Device compliance

I created separate compliance policies for Windows, iOS and Android Enterprise. On Windows, the drive reported 100% encryption with protection off.

## Windows policy

I assigned `cp-win` to my dynamic Windows group, `dyn-win`. I required BitLocker, set the minimum OS build to `10.0.22631.0` and chose to mark devices noncompliant immediately.

![Windows compliance settings with BitLocker required and a minimum OS version](screenshots/03-cp-win-bitlocker-min-os.png)

## Checking the drive

I ran `manage-bde -status C:` on the lab PC. Three lines stood out.

```text
Percentage Encrypted: 100.0%
Protection Status:    Protection Off
Key Protectors:       None Found
```

If I’d stopped at the percentage, I’d have missed the problem. The drive was encrypted, but protection was off. I’d want to see protection enabled and check the next Intune compliance report before calling this resolved.

## Mobile devices

For iOS I blocked jailbroken devices. For Android Enterprise I chose the personally owned work profile and blocked rooted devices. I checked that all three policies appeared in Intune. I didn’t capture a compliance result from a physical phone.

---

[All labs](../) · [Screenshots](screenshots/) · [Next lab: Windows configuration profiles](../Lab-03-Configuration-Profiles/)
