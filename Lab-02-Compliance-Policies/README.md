# Lab 02 — Device Compliance Policies

> Creating Windows, iOS and Android compliance policies and checking why BitLocker showed 100% encryption with protection off.

## What is this project?

I set up three policies in Intune. I wanted Windows PCs to have BitLocker protection, and I wanted to block jailbroken iPhones and rooted Android devices. The surprise came when I checked the drive on the Windows PC.

## The Architecture

```
                     Microsoft Intune
                            │
         ┌──────────────────┼──────────────────┐
      Windows            iOS/iPadOS     Android Enterprise
      cp-win             cp-ios          cp-android
      BitLocker          Jailbreak       Root detection
      Minimum build      check           Work profile
```

## What I Used

- **Intune admin centre** — Devices → Compliance
- **Entra ID** — the dynamic Windows group from [Lab 01](../Lab-01-Entra-Join-and-Dynamic-Groups/)
- **Windows 11** — Command Prompt and `manage-bde`

---

## Part 1 — Choosing a platform

### Available platforms when creating a compliance policy

![Available platforms when creating a compliance policy](screenshots/01-platform-list-no-all-platforms.png)

I started with Windows. I then created separate policies for iOS and Android, since each platform had different device health checks.

## Part 2 — Building the Windows policy

I named the policy `cp-win` and chose **Windows 10/11 compliance policy**.

### Requiring BitLocker and setting the minimum OS version

![Requiring BitLocker and setting the minimum OS version](screenshots/03-cp-win-bitlocker-min-os.png)

I used `10.0.22631.0` as the minimum build for this test. Under **Device Health**, I set BitLocker to **Require**.

### Marking a device noncompliant immediately

![Marking a device noncompliant immediately](screenshots/04-actions-for-noncompliance.png)

I left the action set to **Immediately** and assigned the policy to `dyn-win`. I then checked the drive on the PC to see what Intune would be evaluating.

---

## Part 3 — Checking BitLocker on the PC

```cmd
manage-bde -status C:
```

### BitLocker status on the Windows lab machine

![BitLocker status on the Windows lab machine](screenshots/05-manage-bde-encrypted-protection-off.png)

Three lines in the output tell the story.

| Field | Result |
| --- | --- |
| Percentage Encrypted | 100.0% |
| Protection Status | Protection Off |
| Key Protectors | None Found |

The drive was fully encrypted, but protection was off and there were no key protectors listed. If I'd checked only the percentage, I'd have missed both of those details. I didn't record a follow-up compliance result after this check.

---

## Part 4 — Comparing the mobile policies

For iOS I set **Jailbroken devices** to **Block**. On Android I first had to decide which type of enrolment I wanted to test.

### Creating cp-android for a personally owned device

![Creating cp-android for a personally owned device](screenshots/10-cp-android-basics.png)

I chose **Personally-owned work profile** in Android Enterprise. This gave me a separate set of compliance options for a personal phone used for work.

### Blocking rooted Android devices

![Blocking rooted Android devices](screenshots/11-cp-android-rooted-play-integrity.png)

I set **Rooted devices** to **Block** and left the Google Play integrity checks shown here unconfigured. That kept the test focused on root detection.

---

## What I Learned

Setting BitLocker to **Require** gave me a compliance check. I still had to look at the PC to see why protection was off. I also set up the two mobile policies in Intune, though I haven't tested them on physical phones in this walkthrough.

---

[All labs](../) · [All screenshots](screenshots/) · [Next lab — Device Configuration Profiles](../Lab-03-Configuration-Profiles/)
