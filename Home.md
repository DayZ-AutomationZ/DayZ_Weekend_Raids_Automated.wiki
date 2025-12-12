[![Day-Z-Automation-Z-(1).png](https://i.postimg.cc/cC0H7Jh0/Day-Z-Automation-Z-(1).png)](https://postimg.cc/PpVTTT0R)

DayZ Weekend Raids Automated
Overview

DayZ Weekend Raids Automated is a server-side automation system that enables and disables base raiding automatically based on configurable schedules.
It is designed for servers that want PvE-focused gameplay during the week and controlled raiding during weekends.

No manual admin intervention is required once configured.

Features

Automatically enables raiding during configured raid windows

Automatically disables raiding outside raid times

Fully server-side (no client mod required)

Works with vanilla and modded servers

Customizable raid days and times

Reduces admin workload

Clear and predictable raid rules for players

How It Works

The system checks the server time and compares it against the configured raid schedule.

During raid hours

Base damage is allowed

Raiding is enabled

Outside raid hours

Base damage is blocked

Raiding is disabled

This ensures fair play and prevents offline raiding outside agreed times.

Typical Use Case

This mod is ideal for servers with rules like:

PvE during weekdays

Raiding only on weekends

Limited raid windows per day

Community-friendly survival servers

Example:

Raiding allowed:
Friday 18:00 → Sunday 22:00

Installation

Download or clone the repository

Upload the mod folder to your server

Add the mod to your server startup parameters

Restart the server

Example startup parameter:

-mod=@DayZ_Weekend_Raids_Automated

Configuration

The configuration file allows you to define:

Raid start day(s)

Raid end day(s)

Start and end times

Timezone behavior (server time)

Typical settings include:

Weekend-only raids

Evening-only raids

Custom community schedules

Make sure to restart the server after changing the configuration.

Server-Side Only

This mod is server-side only:

Players do not need to download anything

Works transparently in the background

Safe for public servers

Compatibility

Compatible with:

Vanilla base building

BaseBuildingPlus

Expansion Base Building

Most base-damage-based raiding systems

If your raiding system relies on damage events, this mod will work.

Best Practices

Clearly communicate raid times to players

Combine with server notifications or Discord announcements

Test the schedule locally before deploying live

Keep raid windows consistent to avoid confusion

Troubleshooting

If raiding does not enable or disable correctly:

Verify server time and timezone

Check configuration syntax

Confirm the mod is loaded correctly

Check server logs for script errors

License

Refer to the repository license file for usage and redistribution terms.

Credits

Created and maintained by DayZ-AutomationZ.
Community feedback and contributions are welcome.
