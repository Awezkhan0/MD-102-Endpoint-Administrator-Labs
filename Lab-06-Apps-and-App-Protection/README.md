# Lab 06 — Application Deployment & App Protection

> Deploying Visio to a Windows PC and setting up an Android policy to control where work files can be saved.

## What is this project?

I split this lab into two parts. First I wanted to check whether Visio had reached a Windows device while Intune was still waiting for a status update. I then set up a policy for someone using Microsoft apps on a personal Android phone.

## The Architecture

```
🖥️ Windows 11    → Microsoft 365 Apps → Visio → Launch and sign-in check

📱 Android       → Managed work app   → Save a copy
                                         ├── OneDrive for Business ✓
                                         ├── SharePoint             ✓
                                         └── Local storage          ✗
```

## What I Used

- **Intune** — Windows apps, Managed apps and App protection policies
- **Microsoft 365 Apps** — Visio Online Plan 2
- **Android** — data protection, PIN requirements and conditional launch

---

## Part 1 — Adding Visio in Intune

I opened **Apps → Windows** and selected the Microsoft 365 Apps option for Windows.

### Choosing the Windows app type

![Choosing the Windows app type](screenshots/01-windows-app-types.png)

### Naming the deployment app-m365-visio

![Naming the deployment app-m365-visio](screenshots/03-m365-suite-info-visio.png)

I wanted Visio on its own, so I checked which apps were selected in the suite.

### The standard Office app list

![The standard Office app list](screenshots/05-select-office-apps-list.png)

Visio wasn't in that first list. I found it in the next dropdown under **Select other Office apps**.

### Selecting Visio Online Plan 2 and the 64-bit architecture

![Selecting Visio Online Plan 2 and the 64-bit architecture](screenshots/06-other-office-apps-visio.png)

---

## Part 2 — Checking the installation

### Required install with the status still pending in Intune

![Required install with the status still pending in Intune](screenshots/07-device-managed-apps-waiting.png)

The deployment showed **Waiting for install status**. I checked the Windows Start menu to see whether the app had already arrived.

### Visio under Recently added in the Start menu

![Visio under Recently added in the Start menu](screenshots/08-start-menu-visio-installed.png)

### The sign-in prompt when I launched Visio

![The sign-in prompt when I launched Visio](screenshots/09-visio-sign-in-not-activated.png)

Visio was installed and I could open it. I still needed to sign in to activate it. The portal status, local installation and licence activation were three separate checks.

---

## Part 3 — Choosing the Android apps

I created an Android app protection policy to restrict what someone could do with a work document on a personal phone.

### Selecting the apps the policy would cover

![Selecting the apps the policy would cover](screenshots/11-app-protection-apps-tab.png)

### Comparing selected apps with all Microsoft apps

![Comparing selected apps with all Microsoft apps](screenshots/12-target-policy-to-options.png)

I went with **All Microsoft Apps**. I then moved on to the data protection settings to decide where those apps could send work files.

---

## Part 4 — Controlling where work files can go

### Available destinations for sending organisation data

![Available destinations for sending organisation data](screenshots/15-send-org-data-options.png)

I selected **Policy managed apps** for transfers. Saving a separate copy had its own setting.

### Blocking copies of organisation data

![Blocking copies of organisation data](screenshots/16-save-copies-block.png)

I still wanted people to be able to save their work to the organisation's cloud storage. I opened the exceptions list and selected two services.

### OneDrive for Business and SharePoint selected as exceptions

![OneDrive for Business and SharePoint selected as exceptions](screenshots/17-save-copies-allowed-services.png)

| Save destination | Policy setting |
| --- | --- |
| OneDrive for Business | Allowed |
| SharePoint | Allowed |
| Local storage | Blocked |
| Photo library | Blocked |

### Encryption settings for work data

![Encryption settings for work data](screenshots/14-data-protection-encryption-functionality.png)

I also checked that encryption was required for organisation data.

---

## Part 5 — Access requirements and conditional launch

### Reviewing the app PIN and inactivity settings

![Reviewing the app PIN and inactivity settings](screenshots/18-access-requirements.png)

I checked the minimum PIN length and the inactivity period before moving to **Conditional launch**.

### Conditional launch action for rooted Android devices

![Conditional launch action for rooted Android devices](screenshots/20-conditional-launch-rooted-wipe.png)

For a rooted device I selected **Wipe data** in the app protection policy. This was a setting for work data in the app. I didn't perform a device wipe.

### Reviewing the Android policy before creation

![Reviewing the Android policy before creation](screenshots/22-review-create-summary.png)

The review page showed **All Microsoft Apps**, transfers to policy-managed apps and both storage exceptions.

---

## What I Learned

On Windows I could open Visio while Intune was still waiting for its installation status. For Android my evidence ends at the policy review. My next check would be to open the same document on a phone and try saving it to SharePoint, OneDrive for Business and local storage.

---

[All labs](../) · [All screenshots](screenshots/)
