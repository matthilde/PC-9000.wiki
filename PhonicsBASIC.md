### PhonicsBASIC Overview

PhonicsBASIC is a BIOS Programming BASIC Language for customize and program
your own BIOS. This feature will be supported on the PCX-1500.
PhonicsBASIC external can be downloaded here : _(coming soon)_

***

### PhonicsBASIC Sample Code

```
REM sample_bios.bat
pbasic console-output-typetxt bootscreen.txt
pbasic console-output-write TestBIOS
pbasic console-output-write Reading diskette...
pbasic hardware-readdiskette silent
pbasic console-output-write Booting boot.bat...
pbasic hardware-boot
```

### PhonicsBASIC Reference

```
console-output-write <text>
```
  = Write text (can't write up than 8 words)
```
console-output-typetxt <filename>
```
  = Type the content of a file (see example code)
```
hardware-readdiskette [silent]
```
  = Read diskette
  = [silent] type this argument for remove the message "Loading Diskette..."
```
hardware-boot
```
  = Boot the boot.bat file

```
console-output-asktorun <displayed name> <target file name>
```
  = Ask a file to be runned.
  = <displayed name> Name of the program. Mustn't contain any space.
  = <target file name> Name of the target file to be run.


***
### PhonicsBASIC Integration on the Development edition of PC-9000

PhonicsBASIC is integrated on PC-9000Dev __(coming soon)__