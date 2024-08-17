# Issues regarding grml64-medium 0.1

You found a bug in [grml64-medium 0.1](https://grml.org/) not yet
mentioned on this page? [Please report it via
grml.org/bugs/!](https://grml.org/bugs/) (Please don't forget to add your
name and mailadress so we contact you if we have further questions.) The
grml-team will add bug-reports (plus their possible fixes) to this page
then. Please do not add bug reports without contact information on
*this* page, thanks.

## Some general problems

- Take a look at the [problems webpage in the grml-wiki](problems) and
  [the release
  notes](https://grml.org/changelogs/README-grml64-medium_0.1/).

## A bootoption does not work as it does before!

- Due to the new initial bootprocess (which is based on live-initramfs)
  some bootoptions might not work as expected or changed its behaviour.
  The grml team is working on merging outstanding features. If you think
  you found a bootoption that does not work as expected/documented
  please [report it](https://grml.org/bugs/).

## executing grml-terminalserver fails

- Executing "grml-terminalserver" fails when trying to build the initrd
  with "install: cannot stat \`/live/image/boot/isolinux/linux26': No
  such file or directory"

<!-- -->

        * Solution: update grml-terminalserver package and install nfs-kernel-server running: 'au; agi grml-terminalserver nfs-kernel-server'
        * Workaround if you do not have network access when working with grml-ISO just download [[http://hg.grml.org/grml-terminalserver/raw-file/tip/default_config|default_config]], put it on a writeable device (usb stick, floppy,...) and store it as /usr/share/grml-terminalserver/default_config on the booted grml system
