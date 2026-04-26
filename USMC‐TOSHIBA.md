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

NOTE: The hardware has a bad CMOS battery and it's too difficult to get to for now, so each cold startup will require manually setting system time/date.

After setting boot order to CD-ROM with Ubuntu 16x LTS, was able to boot into the Ubuntu setup, but chose to run RAM tests. After exiting RAM tests (succeeded) the system would no longer boot into Ubuntu setup. Instead, it would try to DHCP the device, fail, then exit Intel boot and try to boot into Windows XP. Tried disabling PXE network boot option and chose RPL, which just counts forever and never resolves.

TODO: Stuck here for now. Cannot boot back into Ubuntu setup CD-ROM. Trying `PgDn` in BIOS and setting "Built-in LAN" to disabled to see if I can bypass whatever is going on.

# Hardware Spec

# Performance Benchmarks