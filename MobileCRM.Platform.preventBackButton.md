Prevents application to close when HW back button is pressed and installs handler which is called instead.

<p>Pass &quot;null&quot; handler to allow the HW back button.</p><p>Works only under OS having HW back button (Android, Windows 10).</p>

## Arguments

**Argument** | **Type** | Description
---|---|---
**handler** | **function()** | Handler function which will be called each time when user presses the Android HW back button.
