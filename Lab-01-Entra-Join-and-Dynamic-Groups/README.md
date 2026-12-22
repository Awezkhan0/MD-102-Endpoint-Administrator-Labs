# Lab 01 · Entra join and dynamic groups

I wanted to see whether my Windows group would also pick up a device that was only registered in Entra.

## Comparing the two records

I started with automatic enrolment and the **Access work or school** screen in Windows. One attempt returned `invalid_client` at the MDM terms of use step. I checked the audit log and group licensing, then compared the device records in Entra.

I used **Validate Rules** to test each condition separately.

| Condition | Joined device | Registered device |
| --- | --- | --- |
| `device.deviceOSType -eq "Windows"` | Matched | Matched |
| `device.deviceTrustType -eq "AzureAD"` | Matched | Didn’t match |

The verification details showed `Workplace` for the registered device. That explained the difference. If I only wanted joined devices in a deployment, filtering by Windows alone would include both.

## A second test with iOS versions

I also tried selecting older iPhones by comparing the OS version with `11.0`. Here’s the first rule I tried.

![Entra rule builder showing an iPhone OS version comparison](screenshots/08-rule-le-not-supported.png)

I changed the test to `-startsWith "11"`. That narrowed the question to versions beginning with 11. It wouldn’t pick up an older version like 10, so I wouldn’t use it to find every device below a minimum version.

---

[All labs](../) · [Screenshots](screenshots/) · [Next lab: Device compliance](../Lab-02-Compliance-Policies/)
