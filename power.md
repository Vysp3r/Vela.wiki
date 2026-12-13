# Battery, UPS and power controls

Open **Settings → Power & Lock**. The **Power profile** selector shows the profiles
advertised by your power management service. Profile details and any errors appear
on the page. The page checks the available controls and current values when opened.

**Battery** and **UPS** each show their own charge, state and time estimates for
present devices. UPower supplies live readings. The launcher footer also shows a
charge percentage when a system battery or UPS is present. Select it to open
Power & Lock.

**Charge limits** are available for supported system batteries. The control toggles
the firmware's threshold policy, and Vela displays the available threshold
information. Your session's authentication agent may ask for authorization. Vela
reads back the result from UPower after a change.

Low-battery alerts appear at 15% and 5% while discharging. Charging or recovery
above 25% rearms the alerts. The system's critical-battery policy remains in charge
of automatic sleep or shutdown.

**Screen Lock** timing is farther down the same page. See [session settings](https://github.com/Vysp3r/Vela/wiki/session).
