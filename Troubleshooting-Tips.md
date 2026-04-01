
# Capturing and sending dumps

> [!WARNING]
> Dump files will contain the entire screen contents for all Terminal windows, or the specific console window if you are targeting `conhost.exe`. Please consider that before following these steps, be careful who you share them with and how you share them, and limit your reproduction steps to capture as little incidental data as possible.

## Capture with Task Manager

When the Terminal is frozen like this, could you grab a dump with Task Manager and send it to us? 

![image](https://user-images.githubusercontent.com/18356694/135876584-e48514d6-26c0-49da-ae28-b8c5d66dc2a3.png)


## Capture automatically

In Windows, you can configure Windows Error Reporting (WER) to generate a dump when an application crashes. 

1. Open `regedit.exe`
1. Open the key `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps`
1. Set the value `DumpFolder` (`REG_EXPAND_SZ`) to the directory you want the dump to be created
1. **IMPORTANT**: set `DumpType` (DWORD) to `2`. We might not get all the relevant info without full dumps. 
1. Optionally, you can prevent WER to keep lots of crash dumps by setting `DumpCount` (DWORD) to a low number

(For more info, see [this link](https://docs.microsoft.com/en-us/windows/win32/wer/collecting-user-mode-dumps)).

Or, you could just run the following in PowerShell:

```pwsh
New-Item -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting" -Name "LocalDumps"
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" -Name "DumpFolder" -Value "%LOCALAPPDATA%\CrashDumps" -PropertyType ExpandString
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" -Name "DumpCount" -Value 10 -PropertyType DWord
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" -Name "DumpType" -Value 2 -PropertyType DWord
```

This should get you a `.dmp` of the terminal whenever it crashes. You can zip the dump(s) up and send it to us, so we can investigate.

Once you're done you can delete the 3 values again:
```pwsh
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" -Name "DumpFolder"
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" -Name "DumpCount"
Remove-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" -Name "DumpType"
```

_(thanks to [this post](https://www.meziantou.net/tip-automatically-create-a-crash-dump-file-on-error.htm))_

## Share with the team

This kinda depends how you're comfortable sharing. It might have PII in it, definitely including whatever output was in the Terminal at the time. There's a little tradeoff between "how easy it is to share" vs "how private I want to be"

You can email it to @zadjii-msft (email address is in his profile), with the usual caveats of security that accompany email. If you're cool with that, ping him in the thread when you send it. A OneDrive (or similar) link would also work about the same.

For the more secure option: you can upload a `.dmp` to Feedback Hub, without making FH try to take the dump itself. If you just drag/drop the dmp to the "Attached" section of FH, it _should_ upload it. 

![image](https://user-images.githubusercontent.com/18356694/185668675-22a98b4f-1ea7-4079-be35-d9597ad77285.png)

Make sure to share the aka.ms link that Feedback Hub generates with the "Share" button - it's impossible to find without that. 

Admittedly, I've never had anyone try the "manually attach to feedback hub" option yet, so idk if that'll actually work 😅 Pick your poison!

# App Execution Alias issues

From Start menu search, look for "App execution alias", which should take you to the Settings app:

![image](https://user-images.githubusercontent.com/18356694/186685905-7dbe858e-a9a8-4c99-9c28-82ce118d6715.png)
![image](https://user-images.githubusercontent.com/18356694/186686058-8ed70b09-814a-473e-ae1d-e2fbbb6c5d52.png)

If that's enabled, then try running `where wt`. If that can't find it, then either the `wt` App Execution Alias isn't enabled, or your %PATH% is messed up. 

First try toggling the App Execution Alias for WT off then in the Settings app. 

If that doesn't work, then make sure `C:\Users\<your user>\AppData\Local\Microsoft\WindowsApps\` is on your PATH.

Still doesn't work? Run `reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\App Paths\wt.exe" /s` in a Command Prompt. The output should look like: 

```
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\App Paths\wt.exe
    (Default)    REG_SZ    C:\Program Files\WindowsApps\Microsoft.WindowsTerminalCanary_1.20.3391.0_x64__8wekyb3d8bbwe\wt.exe
    Path    REG_SZ    C:\Program Files\WindowsApps\Microsoft.WindowsTerminalCanary_1.20.3391.0_x64__8wekyb3d8bbwe
```

(depending on version and branding). 

If it doesn't, then something's _really_ messed up. 

# Capturing a Debug ETL Trace

> [!WARNING]
> Trace files will contain all input and output for all console applications that occurs during the trace duration. Please consider that before following these steps, be careful who you share them with and how you share them, and limit your traces to only short periods of time to avoid capturing any sensitive details.

1. Download the [`Terminal.wprp` file from this repository](https://github.com/microsoft/terminal/blob/main/src/Terminal.wprp) somewhere on your PC. For example, let's put the file at `C:\path\to\Terminal.wprp`
2. From an elevated commandline, run:
```
wpr -start GeneralProfile -start C:\path\to\Terminal.wprp!DefTerm.Verbose
```
3. Reproduce the error.
4. Go back to the elevated commandline window and run:
```
wpr -stop terminal-trace.etl
```
5. Take the `terminal-trace.etl` file and send it to the person who requested that you follow this guide.


# Enabling the debug tap

The "debug tap" is a special mode that lets you see exactly which characters are being sent to the terminal, and exactly what input the Terminal is sending to the client application. This is particularly helpful for debugging rendering and input issues. 

![image](https://user-images.githubusercontent.com/18356694/99067818-f1e7d780-2570-11eb-9790-3e6cce8a96be.png)

To enable the debug tap:

1. Enable debug features by adding `"debugFeatures": true,` to the global settings
2. Hold both the left and right <kbd>alt</kbd> keys, and open a new tab. What you should see is a tab with two panes in it, and the second one will have the "debug tap", showing all the input and output sent to the Terminal.

At this point, you should repro your issue, and be able to see everything that's in/output to the Terminal. If you've been asked to use the debug tap to repro your issue, please copy the output in the second pane to your reply. If your issue has anything to do with input, then maybe also share a screenshot, so we can differentiate between the output and input (the red text).

### Decoding debug tap trace

It's dangerous to go alone, take this: [`win32-input-decoder.py` (gist)](https://gist.github.com/zadjii-msft/661e4d64ffd1d19e11c63367ed94f0e3).

That's a simple python script to try and decode debug tap output to something human-readable

# `script`

This ony really applies for WSL bugs. 

Run `script`, and then reproduce the issue. It should produce a document named `typescript` that contains the raw output from the application that we're receiving in the Terminal. Share that `typescript` file with us.


# DirectX Debugging

This should break into the debugger when there's a DX error

```cmd
d3dconfig apps --add WindowsTerminal.exe
d3dconfig debug-layer debug-layer-mode=force-on
d3dconfig message-break allow-debug-breaks=true
```

Then to reset:
```cmd
d3dconfig --reset
```