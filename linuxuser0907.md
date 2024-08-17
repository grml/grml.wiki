# Issues regarding the grml 2009.05 linuxuser edition

## Differences to grml 2009.05

- Fixed some [known issues from grml 2009.05](grml_2009.05).

## Bugs/Problems

You found a bug in [the grml LinuxUser
edition](http://www.linux-user.de/) not yet mentioned on this page?
[Please report it via grml.org/bugs/!](https://grml.org/bugs/) (Please
don't forget to add your name and mailadress so we contact you if we
have further questions.) The grml-team will add bug reports (plus their
possible fixes) to this page then. Please do not add bug reports without
contact information on *this* page, thanks.

## Some general problems

- Take a look at the [problems webpage in the grml-wiki](problems) and
  [the release notes](https://grml.org/changelogs/README-grml-2009.05/).

## Booting with Qemu does not work

- When booting grml inside qemu does not work please try booting with
  'grml noapic', if that still fails try booting with 'failsafe'.

## grml does not boot on Virtual PC 2007

- grml does not boot on Virtual PC 2007 (for Windows). You have to boot
  either using "failsafe noreplace-paravirt" or "nofb noudev
  noreplace-paravirt". Report and solution by Michael Schierl.

## grml-nessus does not work

- Due to the migration from nessus to openvas and lack of
  openvas-plugins (see
  [\#532937](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=532937))
  the grml-nessus script does not work currently. Workaround: install
  the openvas-client and openvas-server packages and manually download
  the openvas-plugins from [openvas.org](http://openvas.org/).
