# Issues regarding grml-small 2009.05

You found a bug in [grml-small 2009.05](https://grml.org/) not yet
mentioned on this page? [Please report it via
grml.org/bugs/!](https://grml.org/bugs/) (Please don't forget to add your
name and mailadress so we contact you if we have further questions.) The
grml-team will add bug reports (plus their possible fixes) to this page
then. Please do not add bug reports without contact information on
*this* page, thanks.

## Some general problems

- Take a look at the [problems webpage in the grml-wiki](problems) and
  [the release
  notes](https://grml.org/changelogs/README-grml-small-2009.05/).

## Booting with Qemu does not work

- When booting grml inside qemu does not work please try booting with
  'grml noapic', if that still fails try booting with 'failsafe'.

## grml does not boot on Virtual PC 2007

- grml does not boot on Virtual PC 2007 (for Windows). You have to boot
  either using "failsafe noreplace-paravirt" or "nofb noudev
  noreplace-paravirt". Report and solution by Michael Schierl.

## Bootoption grml-small2ram of grml2usb does not work

- When selecting the 'grml-small2ram' bootoption it fails with: "Target
  Filesystem doesn't have /sbin/init. /init: line 233: 6: Bad file
  descriptor". Bug reported by Wernfried Haas and Frank Prochnow. Fixed
  with grml2usb 0.9.7. Fix:
  - either upgrade to grml2usb 0.9.7, or
  - use 'grml toram=grml-small.squashfs' on the bootprompt
