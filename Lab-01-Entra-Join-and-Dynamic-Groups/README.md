# Lab 01 — Entra Join & Dynamic Device Groups

> Joining a Windows PC to Microsoft Entra ID and checking which devices a dynamic group picks up.

## What is this project?

I had two Windows devices in Entra. Both appeared in my Windows group, but only one was joined to the tenant. I wanted to see how I could target just that device without adding it to a group manually.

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

I checked automatic enrolment in Intune, then opened **Settings → Accounts → Access work or school → Connect** on the lab machine.

### The two options in the Windows setup window

![The two options in the Windows setup window](screenshots/02-join-dialog-register-vs-join.png)

The email box takes up most of the window. The option I needed was further down, under **Alternate actions**. I selected **Join this device to Microsoft Entra ID**.

### The error I ran into

One attempt stopped with `invalid_client`. Windows said it couldn't connect to the organisation's MDM terms of use URL. I checked the audit log and found a registration followed by an unregistration. I also checked the membership of my licensing group.

I could see the connection in Windows after the join, but I still wanted to check how Entra had recorded each device. The error alone didn't tell me what caused the failed attempt.

---

## Part 2 — Building the Windows group

I created a dynamic device group called `dyn-win` and used the operating system as the condition.

```
(device.deviceOSType -eq "Windows")
```

### Both Windows devices in dyn-win

![Both Windows devices in dyn-win](screenshots/13-dyn-win-members.png)

The group had two members. That was fine for my Windows policy tests. For a deployment restricted to joined PCs, I needed a more specific rule.

---

## Part 3 — Checking the join type

I opened **Validate Rules**, added both devices and tested the following condition separately.

```
(device.deviceTrustType -eq "AzureAD")
```

### The same two devices tested against the join rule

![The same two devices tested against the join rule](screenshots/11-devicetrusttype-azuread.png)

This time I got one match. I opened **View details** on the failed result. The value Entra returned for that device was `Workplace`, which explained why it didn't match `AzureAD`.

| Entra record | Windows group | Join rule |
| --- | --- | --- |
| Joined | Included | Matched |
| Registered | Included | Didn't match |

I kept the wider Windows group for the next labs. The second rule was a validation test.

---

## Part 4 — Testing an iPhone rule

I also tried building a group for older iPhones. My first attempt used **Less Than or Equal** against the OS version.

### First attempt at comparing the iOS version

![First attempt at comparing the iOS version](screenshots/08-rule-le-not-supported.png)

I then tried matching a version prefix instead.

```
(device.deviceOSType -eq "iPhone") and (device.deviceOSVersion -startsWith "11")
```

### Testing the iPhone rule against the Windows lab PC

![Testing the iPhone rule against the Windows lab PC](screenshots/09-dyn-old-ios-startswith.png)

The Windows PC failed the rule as expected. That was a useful negative test, but I'd need an iPhone to check a positive match. The prefix also changes the scope. It picks out versions beginning with 11 and leaves out earlier versions such as 10.

---

## What I Learned

The most useful part of **Validate Rules** was being able to see the actual value behind a failed condition. Both PCs ran Windows, so the difference only became clear when I looked at the trust type.

---

[All labs](../) · [All screenshots](screenshots/) · [Next lab — Device Compliance Policies](../Lab-02-Compliance-Policies/)
