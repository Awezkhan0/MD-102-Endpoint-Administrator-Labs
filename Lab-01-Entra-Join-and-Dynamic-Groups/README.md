# Lab 01 — Entra Join & Dynamic Device Groups

> Comparing Entra joined and registered Windows devices in a dynamic group.

## What is this project?

I used a dynamic group in Microsoft Entra ID to target Windows devices for Intune policies. Both PCs in my lab appeared in the group, even though only one was Entra joined. I wanted to see whether a rule based on join type would pick out just that PC.

## The Architecture

```
🖥️ Windows lab PC       → Entra joined       → Windows group ✓   Join rule ✓
💻 Second Windows PC   → Entra registered   → Windows group ✓   Join rule ✗
```

## What I Used

- **Windows 11** — Access work or school
- **Microsoft Entra ID** — device records, audit logs and dynamic membership rules
- **Intune** — automatic MDM enrolment

---

## Part 1 — Joining the PC

I checked the automatic enrolment settings in Intune. On the Windows 11 PC, I opened **Settings → Accounts → Access work or school → Connect** and selected **Join this device to Microsoft Entra ID** under **Alternate actions**.

![The Microsoft Entra join option in Windows 11](screenshots/02-join-dialog-register-vs-join.png)

### Checking an enrolment error

On one attempt, Windows returned `invalid_client` and said it couldn't reach the organisation's MDM terms of use URL. In the Entra audit log, I found a device registration followed by an unregistration. I also checked the membership of my licensing group.

The PC later showed as joined in Entra, but I couldn't confirm what caused the earlier error.

---

## Part 2 — Building the Windows group

I created a dynamic device group called `dyn-win` and used the operating system as the condition.

```
(device.deviceOSType -eq "Windows")
```

### Both Windows devices in dyn-win

![Both Windows devices in dyn-win](screenshots/13-dyn-win-members.png)

Both PCs met the rule because they ran Windows. That meant I needed another way to tell the joined PC apart from the registered one.

---

## Part 3 — Checking the join type

I opened **Validate Rules**, added both devices and tested the following condition separately.

```
(device.deviceTrustType -eq "AzureAD")
```

### The same two devices tested against the join rule

![The same two devices tested against the join rule](screenshots/11-devicetrusttype-azuread.png)

Only the joined PC matched. When I opened **View details** for the other PC, Entra showed `Workplace` as its trust type. That's the value for a registered device.

| Entra record | Windows group | Join rule |
| --- | --- | --- |
| Joined | Included | Matched |
| Registered | Included | Didn't match |

I only tested the join rule in **Validate Rules**. I kept the original Windows rule on `dyn-win` for the later labs.

---

## What I Learned

Before assigning an Intune policy, I'd check which devices the group actually includes. In this case, checking the operating system alone would have put both PCs in scope, even if I only wanted to target the joined one.

---

[All labs](../) · [All screenshots](screenshots/) · [Next lab — Device Compliance Policies](../Lab-02-Compliance-Policies/)
