# Issues regarding grml-medium 2009.10

You found a bug in [grml-medium 2009.10](https://grml.org/) not yet
mentioned on this page? [Please report it via
grml.org/bugs/!](https://grml.org/bugs/) (Please don't forget to add your
name and mailadress so we contact you if we have further questions.) The
grml-team will add bug reports (plus their possible fixes) to this page
then. Please do not add bug reports without contact information on
*this* page, thanks.

## Some general problems

- Take a look at the [problems webpage in the grml-wiki](problems) and
  [the release
  notes](https://grml.org/changelogs/README-grml-medium-2009.10/).

## Fails to boot on some older AMD systems

- Grml fails to boot on some olders AMD systems, see
  [issue753](http://bts.grml.org/grml/issue753). (Daily ISOs which
  address this issue will be available after kernel 2.6.32 has been
  released.)

## Bootsplash isn't visible

- Some (few) systems might not present a bootsplash (see
  [issue757](http://bts.grml.org/grml/issue757)). Problem seems to be
  caused by
  [EFI](http://en.wikipedia.org/wiki/Extensible_Firmware_Interface). The
  [grml daily ISOs](http://daily.grml.org/) already include a fix for
  this problem.

## Memtest86+ bootentry doesn't work within GRUB2

- The GRUB2 memtest86+ bootmenu option does not work as-is (note that
  Grml uses Isolinux by default, so unless you either select GRUB2 from
  the boot menu or dd(1) it onto a USB stick, CF/SD card,... you won't
  be affected at all). Workaround: replace 'linux' with 'linux16' (type
  'e' to edit the entry, move right, type '16' and hit ^X to boot).
