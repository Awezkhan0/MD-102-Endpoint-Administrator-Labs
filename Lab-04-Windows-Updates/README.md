# Lab 04 · Windows Update rings

I created a Windows Update ring called `ring-pilot` and assigned it to `dyn-win`, which had two devices at the time.

## Comparing the ring with Windows Settings

I set a 14-day deadline for feature updates, seven days for quality updates and a two-day restart grace period. I left both deferrals at zero.

On the PC, I opened **Windows Update → Configured update policies**. I could see the deadlines alongside the zero-day deferrals, with Mobile Device Management listed as the source. Seeing both on the same screen helped me separate when an update is offered from how long the device has to install it.

## Pausing one type of update

I paused quality updates, then checked the two status fields on the ring.

![Pilot ring showing quality updates paused for 35 days and feature updates still running](screenshots/05-quality-paused-35-days.png)

**Quality** showed 35 days remaining. **Feature** still showed Running. The same screen also showed one check-in error, so I couldn’t say the whole pilot had applied the ring successfully.

I also looked at targeting Windows 11 25H2 and the options for expediting a quality update. I only went as far as the deployment settings in these notes.

---

[All labs](../) · [Screenshots](screenshots/) · [Next lab: Defender and device clean-up](../Lab-05-Endpoint-Security-and-Cleanup/)
