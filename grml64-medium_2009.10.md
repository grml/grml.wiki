# Issues regarding grml64-medium 2009.10

You found a bug in [grml64-medium 2009.10](https://grml.org/) not yet
mentioned on this page? [Please report it via
grml.org/bugs/!](https://grml.org/bugs/) (Please don't forget to add your
name and mailadress so we contact you if we have further questions.) The
grml-team will add bug reports (plus their possible fixes) to this page
then. Please do not add bug reports without contact information on
*this* page, thanks.

## Some general problems

- Take a look at the [problems webpage in the grml-wiki](problems) and
  [the release
  notes](https://grml.org/changelogs/README-grml64-medium-2009.10/).

## Memtest86+ bootentry doesn't work within GRUB2

- The GRUB2 memtest86+ bootmenu option does not work as-is (note that
  Grml uses Isolinux by default, so unless you either select GRUB2 from
  the boot menu or dd(1) it onto a USB stick, CF/SD card,... you won't
  be affected at all). Workaround: replace 'linux' with 'linux16' (type
  'e' to edit the entry, move right, type '16' and hit ^X to boot).
