# Advisories

- [[RISE-2007001] Apple Mac OS X 10.4.x Kernel shared_region_map_file_np() Memory Corruption](https://github.com/risesecurity/advisories/raw/HEAD/RISE-2007001.txt)  
  The shared_region_map_file_np function in Apple Mac OS X 10.4.8 and earlier kernel allows local users to cause a denial of service (memory corruption) via a large mappingCount value.
- [[RISE-2006002] FreeBSD 5.x Kernel i386_set_ldt() Integer Overflow Vulnerability](https://github.com/risesecurity/advisories/raw/HEAD/RISE-2006002.txt)  
  Integer overflow vulnerability in the i386_set_ldt call in FreeBSD 5.5, and possibly earlier versions down to 5.2, allows local users to cause a denial of service (crash) and possibly execute arbitrary code via unspecified vectors, a different vulnerability than CVE-2006-4178. Integer signedness error in the i386_set_ldt call in FreeBSD 5.5, and possibly earlier versions down to 5.2, allows local users to cause a denial of service (crash) via unspecified arguments that use negative signed integers to cause the bzero function to be called with a large length parameter, a different vulnerability than CVE-2006-4172.
- [[RISE-2006001] X11R6 XKEYBOARD Extension Strcmp() Buffer Overflow Vulnerability](https://github.com/risesecurity/advisories/raw/HEAD/RISE-2006001.txt)  
  Buffer overflow in the Strcmp function in the XKEYBOARD extension in X Window System X11R6.4 and earlier, as used in SCO UnixWare 7.1.3 and Sun Solaris 8 through 10, allows local users to gain privileges via a long _XKB_CHARSET environment variable value.

[^1]: Descriptions from [MITRE CVE List](https://www.cve.org/).
