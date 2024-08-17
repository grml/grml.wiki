# grml develmeeting 2008

## Done / TODO

- Next release name: Schluchtenscheisser
- Version schema: grml\[-flavour\]\[64\] YYYY.MM - codename \$CODENAME
- Rework of [grml.org/team/\]: make a difference between core developers
  and contributors \* Search for new developers via homepage, press
  announcements, mailinglists, grml booth at events. Jobs: \* Grafiker
  (Wallpapers, CD-cover, etc.) \* Homepage (Wartung und
  Aktualisierungen, Relaunch) \* Tester \* Code review, audit \* Doku
  schreiben \* Paketierer \* Infrastrutkurbetreuung \* Presse \* Bug
  hunter \* Accessibility \* Officially release online docs (hg-autodoc)
  \* Test possible hg-\>git migration \* Provide autobuild system for
  Debian packages (x86/amd64) \* Single API to get path and config for
  grml kernel and addons (API used from grml2usb, grml2hd and
  grml-terminalserver) \* Kernelbuild framework \* automatic build of
  netbootpackage on daily.grml.org or integration of netboot features in
  the main initramfs ===== hg to git migration ===== \* Provide complete
  git multiuser environment useable for migration \* gitweb -
  https://git.grml.org (''\$projectroot = "/var/cache/git"'') \*
  git-daemon - git://git.grml.org:REPONAME (base-path=/var/cache/git
  /var/cache/git)\\ \* gitosis - ssh://git@git.grml.org/REPONAME \*
  migration using
  \[\[git://repo.or.cz/fast-export.git\|hg-fast-export.sh](https://grml.org/team/)
  - NOTE: does not support multiple heads on one branch
  - merge all heads on hg.grml.org or convert to real branches
  - grml-runit, grml-terminalserver, hg-doc, grml-kernel

## To discuss list

- docu for new developers (also reference for existing developers)
- kernel upgrades within grml-live (meta packages? build process?)
- Bug-Squashing-Party through [grml's BTS](http://bts.grml.org/grml/)?
