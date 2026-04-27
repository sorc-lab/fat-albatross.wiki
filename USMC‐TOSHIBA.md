# TODOs
* Remove l-ion battery. Old, could be swollen.
* Copy paste over and edit the basic ubuntu 16 OS instructions into separate page.
* Copy paste over and edit the basic network setup instructions from an Ubuntu x install into separate page.
* Copy paste over and edit the basic security setup instructions from an Ubuntu x install into separate page.
* Begin setup process and install instructions for Java Spring Boot development via SSH workflow. Separate page for development SDLC.
* Move these TODOs into GitHub Projects page for tracking.
* Basic legacy laptop hardware setup instructions for generic stuff like allowing lid close not to affect any sleep behavior, etc. Need to disable speakers as well on this particular laptop.

# BIOS
Very hard to get into BIOS. You need to power off, hold the `esc` key, then press power and it will show a "system check" screen that allows you to press `F1` to get into BIOS.

(!) NOTE: The hardware has a bad CMOS battery and it's too difficult to get to for now, so each cold startup will require manually setting system time/date.
(!) NOTE: CD-ROM drive is the ONLY boot option I have other than HDD. The CD-ROM drive is unreliable and requires several tries to get into OS setup.

# Install Legacy OS for i686
This hardware requires the following to get a working OS installed.
* Debian 12.12.0 i386 netinst
* Plop Boot Manager (Windows XP) -- See Issues below.

## Issues
* The CD-ROM drive was broken or not functioning well enough to reliably install from an OS disc.
* BIOS did not have a USB option in its boot order settings.
* USB CD-ROM also would not work even if there were a USB boot options. See details below for workaround.

## Solution: Windows XP Plop Boot Manager
It was required to install a 3rd party boot manager to add USB boot device option from the Windows XP boot screen:
https://www.plop.at/en/bootmanager/download.html

Once downloaded, it had to be manually transferred via USB stick with the .zip over to the USMC-TOSHIBA. Once unzipped, there was a .bat file that was executed to install the boot manager: `InstallToBootMenu.bat`

## Flash Debian ISO to USB
Even after adding USB as a boot option, the USB CD-ROM device was still not able to install the Debian boot loader onto disc. CD-ROM just wasn't an option.

### Download Debian 12 for i686 32-bit
https://cdimage.debian.org/cdimage/archive/12.12.0/i386/iso-cd/
`debian-12.12.0-i386-netinst.iso`

### Flash OS to USB via Rufus
Flashing a bootable USB stick is straight forward enough once Rufus is installed on a Windows machine.
Finally, with USB boot option added, it was able to install Debian via USB stick.

## Installation Options
LVM with `/home`, `/var`, and `/tmp` partitions. Only went with essential packages and SSH, but did not choose desktop or GNOME related stuff.
Just about every useful base Linux command is unrecognized if logged in as regular user. It is assumed with this bare bones install that root user will be operating the machine exclusively. Initiate root user via logging in as root, or `su -`.

(!) NOTE: After install, only `root` user can do anything useful until other users are setup to execute commands.
(!) NOTE: If installed with SSH, you can login as regular user and issue `su -` to enter `root` user shell.

# Hardware Spec

# Performance Benchmarks