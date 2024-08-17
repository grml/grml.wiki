# Issues regarding grml-medium 2009.05

You found a bug in [grml-medium 2009.05](http://grml.org/) not yet
mentioned on this page? [Please report it via
grml.org/bugs/!](http://grml.org/bugs/) (Please don't forget to add your
name and mailadress so we contact you if we have further questions.) The
grml-team will add bug reports (plus their possible fixes) to this page
then. Please do not add bug reports without contact information on
*this* page, thanks.

## Some general problems

- Take a look at the [problems webpage in the grml-wiki](problems) and
  [the release
  notes](http://grml.org/changelogs/README-grml-medium-2009.05/).

## Booting with Qemu does not work

- When booting grml inside qemu does not work please try booting with
  'grml noapic', if that still fails try booting with 'failsafe'.

## DNS does not work when booting via PXE

- When booting via PXE the /etc/resolv.conf is not set up accordingly
  due to use of resolvconf. Reported and bugfix by Andreas Thienemann.
  Solution for users:
  - The [netboot
    packages](http://wiki.grml.org/doku.php?id=terminalserver#grml_netboot_packages)
    include the fix already.
  - If you don't use the provided netboot packages just execute 'au ;
    agi live-initramfs' before starting grml-terminalserver.

## Poweroff doesn't work when booting via PXE

- When booting via PXE and using 'poweroff' the system isn't powered off
  [issue677](http://bts.grml.org/grml/issue677). Reported and bugfix by
  Andreas Thienemann. Fixed with upload of grml-etc 1.1.16.

## grml does not boot on Virtual PC 2007

- grml does not boot on Virtual PC 2007 (for Windows). You have to boot
  either using "failsafe noreplace-paravirt" or "nofb noudev
  noreplace-paravirt". Report and solution by Michael Schierl.

## Bootoption grml-medium2ram of grml2usb does not work

- When selecting the 'grml-medium2ram' bootoption it fails with: "Target
  Filesystem doesn't have /sbin/init. /init: line 233: 6: Bad file
  descriptor". Bug reported by Wernfried Haas and Frank Prochnow
  ([issue680](http://bts.grml.org/grml/issue680)). Fixed with grml2usb
  0.9.7. Fix:
  - either upgrade to grml2usb 0.9.7, or
  - use 'grml toram=grml-medium.squashfs' on the bootprompt

## Dillo is unavailable but referenced in menu of Fluxbox and Pekwm

- The menus of flubox and pekwm list the unavailable browser named Dillo
  ([issue681](http://bts.grml.org/grml/issue681)). Dillo was replaced
  with xlinks2. Bug reported by Frank Prochnow. Fix: manually invoke
  xlinks2 instead of dillo (for example via invoking from x-terminal).
