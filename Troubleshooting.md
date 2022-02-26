## Troubleshooting
Here you will find information related to error solving and similar

 - [Known Issues](#known-issues)
 - [Common Problems](#common-problems)

## Known Issues
 - **ElevenClock shows a weird font overlapping characters like the `T` and the `u` on Tuesday**<br>
    This is because Qt's Font Kerning is broken with Variable fonts. A possible solution could be setting a custom font from the settings window

 - **The clock flashes when clicking the taskbar or hides when opening the start menu**<br>
    This happend because of Microsoft's z-index policy, where a focused window (in this case the taskbar) cannot be overlapped by an unfocused window (the clock). The clock will show again when the taskbar loses focus. 

 - **Clicking the clock in a secondary screen shows the calendar in the main monitor**<br>
    Yes, this happens and can't be fixed. Best we can do is hope that Microsoft enables a multi-monitor calendar at some point.

 - **Clicking the clock opens the PowerToys mute button instead of the calendar**<br>
    You will need to change the key combination for the PowerToys mute menu to <kbd>Win</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> or something similar to avoid interferences

## Common Problems
**Q: Something is not working as intended / ElevenClock is crashing**<br>
A: Reset ElevenClock. To do that, if you can launch ElevenClock Settings, scroll down to `Debugging information` and click on `Reset`. If ElevenClock is not launching or crashes, remove the folder named `.elevenclock` in your user directory.<br>

**Q: The clock shows misplaced/blurry**<br>
A: Please follow the instructions detailed [in this discussion](https://github.com/martinet101/ElevenClock/issues/409#issuecomment-1001066088)

**Q: The clock shows over fullscreen**<br>
A: Enable `Hide the clock in fullscreen mode` on the settings window, under `Clock Settings`<br>

**Q: The clock shows over Remote Desktop, Cytrix Workspace or VMWare**<br>
A: Enable `Hide the clock when RDP Client or Cytrix Workspace are running (Old method)` on settings, under `Fixes and experimental features`<br>

**Q: Can ElevenClock be in my language?**<br>
A: Yes, just take a look at [TRANSLATION.md](https://github.com/martinet101/ElevenClock/wiki/Translating-ElevenClock)<br>

**Q: My antivirus is telling me that ElevenClock is a virus/My antivirus is uninstalling ElevenClock/My browser is blocking ElevenClock download**<br>
A: Just whitelist ElevenClock on the antivirus quarantine box/antivirus settings<br>

**Q: The clock shows seconds when the "Show Seconds" settings is disabled**<br>
A: Check that you don't have seconds set in your regional settings and disable seconds following this [article's instructions](https://www.howtogeek.com/325096/how-to-make-windows-10s-taskbar-clock-display-seconds/) (Other guides might not work)<br>

**Q: ElevenClock does not show the correct time zone when time zone is changed**<br>
A: Just restart ElevenClock (Right-click clock -> Restart ElevenClock)<br>

**Q: The main clock does not get modified when enabling seconds, etc.**<br>
A: Enable `Show the clock on the primary screen` on the settings window, under `Clock Settings`