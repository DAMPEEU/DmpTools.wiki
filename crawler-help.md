MAINTAINER OF THIS HELP: [David Droz](https://github.com/david-droz)
# Error codes for Crawler

*IntegrityErrors*:
Errors which concern the integrity of the files; these are more severe than simple access errors and usually require special treatment

* 1001: one or more branches are missing
* 1002: only raised by flight data: raised if house-keeping trees are missing in flight data
* 1003: PDG ID mismatch
* 1004: zero events - thrown if files are empty, but readable
* 1005: found events out of energy range according to header

*AccessErrors*:
all kinds of access errors should return 2000, these errors should include the ones thrown by XrootD if the underlying calls fail. May be temporary.

* 3000: raised if crawler segfaults, thrown if message == 'problem in C++; program state has been reset'