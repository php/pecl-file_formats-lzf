# Unreleased


# Version 1.7.1 - 2026-12-04

- fix for extended `php_stream_filter_ops` with seek method in PHP 8.6

# Version 1.7.0 - 2022-01-04

- drop support for PHP 7.1 and older
- add type hinting

# Version 1.6.8 - 2020-04-16

- fix filter prototype for 7.2+

# Version 1.6.7 - 2018-12-20

- increase compression buffer up to 104% to avoid failure when output is larger than input
- don't try to compress very large input (>4GB)

# Version 1.6.6 - 2017-05-29

- update bundled liblzf to 3.6

# Version 1.6.5 - 2016-04-03

- optimize `lzf_decompress` on large input (~20%)
- use safe allocation to avoid integer overflow

# Version 1.6.4 - 2016-04-02

- Fixed bug #70727 `zend_mm_heap` corrupted when uncompressed size multiple of 1024

# Version 1.6.3 - 2015-04-20

- PHP 7 compatibility
- move liblzf sources to /lib directory
- add --with-liblzf option to use system liblzf
- add LICENSE file in documentation
- adapt Windows build (Anatol)
- add arginfo for reflection

# Version 1.6.2 - 2012-07-08

- Fixed package.xml

# Version 1.6.1 - 2012-07-06

- Fixed build on PHP 5.3+

# Version 1.5.2 - 2009-02-22

- Fixed segfault in phpinfo()

# Version 1.5.1 - 2009-02-22

- Updated bundled library to the newest version (3.4).

# Version 1.5.0 - 2008-07-01

- Updated bundled library to the newest version (3.2).

# Version 1.4 - 2006-07-06

- Bugfix release.

# Version 1.3 - 2004-08-14

- Upgraded bundled liblzf to the latest version.

# Version 1.2 - 2004-01-07

- Added test files and improved PEAR installer support.

# Version 1.1 - 2003-10-25

- Broken win32 build fixed.

# Version 1.0 - 2003-10-24

- This release adds win32 support.

# Version 0.1 - 2003-10-14

- This is the first release of LZF extension.

