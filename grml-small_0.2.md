# Issues regarding grml-small 0.2

You found a bug in [grml-small 0.2](https://grml.org/) not yet mentioned
on this page or in [the grml bug tracking
system](http://bugs.grml.org/)? [Please report
it!](https://grml.org/bugs/) (Please don't forget to add your name and
mailadress so we contact you if we have further questions.)

## hard disk installation

- /etc/init.d/grml-reboot and /etc/init.d/grml-halt are executed twice
  on reboot/halt. Fix: deactivate grml-reboot and grml-halt in file
  /etc/runlevel.conf (set '0' and '6' to '-'). \[notice by
  [mika](https://grml.org/team/)\]

## bootoption 'forensic' does not ignore RAID devices

- Partitions of type 0xfd are scanned and automatically assembled into
  RAID arrays by the kernel. The forensic bootoption does not take care
  of this yet, please boot using 'forensic raid=noautodetect' therefor.
