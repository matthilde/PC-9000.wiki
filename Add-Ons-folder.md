## The Add-Ons Folder
### Supported since PC-9000 V1 _(command-line BIOS)_, PipeDOS 1.0, BBMenu v0.1 and Wendows 96 _(coming soon)_

The Add-Ons Folder is a folder which contains batch files that you can run on different operating systems.
It's mostly used on BaseBoot Menu and PipeDOS but will be supported by Wendows soon.
It contains external commands for enhance possibilities on creation of addons.


***
### What is planned for the PCX-1500 about this?

**A new version of the Add-Ons system : VapeADDON**
VapeADDON will support a new kind of way to program them. Also for run old addons, the 'addon_old' folder will be added

```
REM sample_addon.bat - Sample VapeADDON

if "%~1"=="main" (
  echo Sample Add-On. Main Function
)

if "%~1"=="loop" (
  echo Looped Function
  pause>nul
)
```

It uses the command-line arguments system for make functions. A bit like C++ or C#.
The main function is a function that will run once the program is started.
The loop function will endlessly loops 'til the program ask to stop.

In the VapeADDON Loading system on Operating Systems, it will look like that :
```
REM os_vapeaddon_loader.bat
@echo off
: main
pause>nul

if exist sample_addon.bat (
  call sample_addon.bat main
  
  goto addonloop
)

: addonloop
call sample_addon.bat loop
if stop.t exist (
  del stop.t
  goto main
)
goto addonloop
```

An external command will be added inside the addon folder : StopLoop.bat. Once called, this program will make a file that the host OS will detect for stop the loop. Here's an example :

```
REM loop_break_sample.bat

if "%~1"=="main" (
  REM Nothing goes here
)

if "%~1"=="loop" (
  echo This loop will be instantanly stopped so it will show this message once.
  call StopLoop
)
```

***
### How do I install an addon?

Just put it inside the "addon" folder.