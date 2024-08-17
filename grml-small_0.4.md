# Issues regarding grml-small 0.4

You found a bug in [grml-small 0.4](https://grml.org/) not yet mentioned
on this page? [Please report it via
grml.org/bugs/!](https://grml.org/bugs/) (Please don't forget to add your
name and mailadress so we contact you if we have further questions.) The
grml-team will add bug-reports (plus their possible fixes) to this page
then. Please do not add bug reports without contact information on
*this* page, thanks.

## Some general problems

- Take a look at the [problems webpage in the grml-wiki](problems) and
  [the release notes](https://grml.org/files/README-0.4-small.php).

## Dialog's timeout is broken

- --timeout option of dialog does not work in version 1.1-20070409-2.
  Usage example: 'dialog --timeout 1 --msgbox "foobar" 0 0"'. See
  [\#418905](https://bugs.debian.org/418905) for details. Fix: upgrade
  dialog to version dialog \>=1.1-20070514-1.
