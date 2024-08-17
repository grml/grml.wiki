# Release party

This page coordinates work of bringing a release towards a stable
release.

## Unsorted todos

- update [kernel 2.6.33-grml](http://bts.grml.org/grml/issue763)
- [Grml CD content](https://grml.org/cds/) (one further page of text) -
  <http://etherpad.com/nqSJaMqosm>

## Test environments

| Task        | Release | Tester | Notes                                   |
|-------------|---------|--------|-----------------------------------------|
| laptop      | \-      | \-     | \-                                      |
| kvm         | rc1     | mru    | takes some time for creating dev (udev) |
| qemu        | \-      | \-     | \-                                      |
| virtualbox  | \-      | \-     | \-                                      |
| virtualpc   | \-      | \-     | \-                                      |
| vmware      | \-      | \-     | \-                                      |
| workstation | \-      | \-     | \-                                      |

## Grml-tools related testing

| Task                | Release | Tester | Notes            |
|---------------------|---------|--------|------------------|
| grml2hd             | 1.3.5   | mru    | lilo, grub (mbr) |
| grml2usb            | 0.9.22  | mru    | tested syslinux  |
| grml-debootstrap    | \-      | \-     | \-               |
| grml-terminalserver | attingo | mru    | worked           |
| grml-x              | \-      | \-     | \-               |

## Bugfixing

| Issue | Assigned to | Notes |
|----|----|----|
| [issue839](http://bts.grml.org/grml/issue839) | \- | Keyboard Locale incorrect for default grml boot |
| [issue837](http://bts.grml.org/grml/issue837) | \- | grml-etc: /etc/motd does not exist on resulting ISO |
| [issue833](http://bts.grml.org/grml/issue833) | mrud - done | grml2usb should not ask any question if option --force is present |
| [issue789](http://bts.grml.org/grml/issue789) | mru | possible problems when unmounting live-rw partition on reboot |
| [issue823](http://bts.grml.org/grml/issue823) | mru | persistency: /dev/pts mounted several times |

## Bootoption related tests

| Boooption    | Release | Tester | Notes             |
|--------------|---------|--------|-------------------|
| bootfrom=    | \-      | \-     | \-                |
| findiso=     | rc1     | mru    | worked            |
| isofrom=     | \-      | \-     | \-                |
| keyboard=de  | \-      | \-     | \-                |
| lang=de      | \-      | \-     | \-                |
| netconfig=   | rc1     | mru    | \-                |
| netscript=   | rc1     | mru    | used in autotests |
| toram=       | \-      | \-     | \-                |
| xkeyboard=de | \-      | \-     | \-                |

Feel free to grab
[grml-cheatcodes.txt](https://git.grml.org/?p=grml-live.git;a=blob_plain;f=templates/GRML/grml-cheatcodes.txt;hb=HEAD)
and add further bootoptions you've tested.
