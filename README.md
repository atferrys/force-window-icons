# Force Window Icons
Forces selected applications to use their executable's main icon for all their windows, useful for replacing Qt app icons, or to show the correct "Never combine" taskbar icons for applications that ignore your redirected resources.

Force Window Icons **DOES NOT** change the icons by itself, the icon replacement must be done with other mods like [Resource Redirect](https://windhawk.net/mods/icon-resource-redirect) or [UWP Assets Redirect](https://windhawk.net/mods/uwp-assets-redirect) (for traditional Win32 programs, and UWP apps, respectively).

To restore the original window icons after disabling the mod, you must restart your target applications or reopen their windows.

# How to
Force Window Icons does not target any application by default, you will need to target them by doing this:
 1. Go to the **Advanced** tab here in the Windhawk mod page.
 2. Add executable names or full paths to the **Custom process inclusion list** (for example, `chrome.exe` or `C:\Program Files\MyApp\Application.exe`).
 3. Save the settings.

# Example: Before and After
Here's an example with some applications that usually ignore redirected icons for their windows:

### Before
![Before example with the Never combine taskbar option](https://raw.githubusercontent.com/atferrys/force-window-icons/main/docs/example-before.png)

### After
![After example with the Never combine taskbar option](https://raw.githubusercontent.com/atferrys/force-window-icons/main/docs/example-after.png)