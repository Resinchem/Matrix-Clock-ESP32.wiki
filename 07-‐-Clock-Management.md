The Clock Management page is accessed via the link under the Clock Mode button.

![07a_ClockManage_Link](https://github.com/user-attachments/assets/b05f96f6-e797-4cae-9efb-461e40e3df14)

_Note: The display will automatically be switched to Clock mode when clicking the 'Manage' link._

![07b_ClockManage_Page](https://github.com/user-attachments/assets/bf01ab38-1e50-45d2-a476-5975645558da)

The top section shows the current date and time for the controller.  While the date is not shown on the display, it is important for things like auto-adjusting the time for daylight savings time.  The date and time displayed are "static" as of the time the page was loaded.  You can click the refresh link to update the displayed date and time.

### Syncing the Date and Time

If you have setup the clock to auto-sync to an NTP server (see Time Sync settings under Using the Web Settings), the Sync Now button can be used for force a sync with the server.  However, note that you cannot 'force' a sync operation any more often than the sync interval defined under the main settings.  If a sync interval of 60 minutes is defined and the clock auto-synced 20 minutes ago, clicking this button has no effect (but doesn't hurt anything either).

### Manually Setting the Date and Time

If you do not want to use an external NTP server for the date and time, you can disable the auto-sync option on the main settings page (remember to save as new boot defaults and reboot).  Once disabled, you can manually specify the date and time.  The time needs to be entered in 24-hour/military format (e.g 2 pm = 14).  The date and time will be applied as soon as you click the 'Set Time' button.

When disabling sync and manually setting the time, some drift over time should be expected.  This is simply due to the internal clock and processing required by the firmware.  The time may drift up to a couple of seconds a day, depending on how much external processing is required (e.g. how often you are making changes via the web interface or physical controls).  For this reason, you may need to reset the clock from time to time when using the manual method.

**IMPORTANT NOTE**:  If you do not disable the auto-sync to NTP on the main settings page, any date or time that you manually enter will be applied and shown on the clock.  But the next time a sync occurs (based on sync interval), the controller will resync its date and time with the NTP server, overwritting any manually entered values.

_Currently, there are no local management settings for temperature.  All temperature-related options are on the main settings page._

