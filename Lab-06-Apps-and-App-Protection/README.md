# Lab 06 · App deployment and protection

I used Visio to test app deployment on Windows, then switched to Android to explore what happens to work files inside managed apps.

## Installing Visio

I chose **Visio Online Plan 2** in the Microsoft 365 Apps configuration. Intune initially showed **Waiting for install status**, so I checked the PC directly.

![Visio Online Plan 2 selected under other Office apps](screenshots/06-other-office-apps-visio.png)

Visio appeared in the Start menu and opened to a sign-in prompt. That confirmed I could launch the app. Activation was still a separate step.

## Saving work files on Android

I set up an app protection policy for Microsoft apps. I wanted users to be able to keep a work document in OneDrive for Business or SharePoint without saving a copy to local storage.

![OneDrive for Business and SharePoint selected as exceptions to the block on saving copies](screenshots/17-save-copies-allowed-services.png)

I set **Send org data to other apps** to **Policy managed apps**, blocked saving copies and selected the two permitted services. I checked those choices on the policy review screen.

The next test would be to open the same document on an Android phone and try all three destinations with a targeted account. The review screen confirms the configuration, but it can’t show what happened on the phone.

---

[All labs](../) · [Screenshots](screenshots/)
