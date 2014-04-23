= 28 June 2013 =
 * Version ''1.8.130420'' is here with the latest tz database changes (''2013c'').
 * Fixed an alias issue for ''US Eastern Standard Time''.

= 12 February 2013 =
 * Version ''1.8.121113'' is here with the latest tz database changes (''2012j'').
 * Added a new '''TZDBLIB''' project that provides C API library on top of the package.

= 03 January 2012 =
 * Updated all links to the new IANA site for the Time Zone Database.
 * Version ''1.7.111102'' is here with the latest tz database changes.
 * Fixed the '''''TZ Visualizer''''' to display all types of changes in the year.

= 27 June 2011 =
 * Version ''1.7.110627'' is here with the latest tz database changes.

= 27 March 2011 =
 * Version ''1.7.110314'' is here with the latest tz database changes.

= 8 February 2011 =
 * Version ''1.7.110207'' is here with the latest tz database changes.

= 31 January 2011 =
 * Version ''1.7.110124'' is here with the latest tz database changes.

= 2 November 2010 =
 * Version ''1.7.101101'' is here with the latest tz database changes.

= 28 October 2010 =
 * Version ''1.7'' now compiles on '''Delphi 7'''. Getting my hands on a Delphi 7 copy was very painful ... so enjoy a version that DOES actually work.

= 27 October 2010 =
 * New version released (''1.6.101025''). No fixes, just updated the bundled database to 2010n.
 * '''''TZDB''''' now has a [http://groups.google.com/group/delphi-tzdb discussion group]. All project updates and news are broadcast there.

= 26 October 2010 =
 * Version 1.6 released. Now supports '''Delphi 6''' and '''[http://www.freepascal.org/ FreePascal] 2.0'''. Better conditional defines.

= 24 October 2010 =
 * Version 1.5 released. This is the first version that can be build with [http://www.freepascal.org/ FreePascal] 2.4.0 (both x86 and x64). Minimal Delphi version reduced to 7.
 * Hotfix version 1.4 released. Fixed more building problems on '''Delphi 2009'''. Use [http://docwiki.embarcadero.com/VCL/en/Types.TStringDynArray TStringDynArray] on Delphi 2009 instead of {{{TArray<string>}}}.

= 21 October 2010 =
 * Hotfix version 1.3 released. Fixed building on '''Delphi 2009'''. Instead of [http://docwiki.embarcadero.com/VCL/XE/en/Timespan.TTimeSpan TTimeSpan] (present on Delphi 2010 and higher) ''Int64'' (seconds) values are used for UTC offsets.

= 20 October 2010 =
 * Support for Delphi 2009 and 2010 added. Features of XE's TTimeZone class included into the pre-XE version of '''''TZDB'''''.
 * Removed ''solar87/88/89'' files from the normal TZDB distribution. Those are not useful.
 * Fixed a conversion flaw in ''ToLocalTime'' and ''ToUniversalTime''. I was passing invalid period DSTs incorrectly. It was a corner case.
 * Simplify some internal methods.
 * Caching now uses time zone's ID rather than the requested ID. What this means is that you can request an ALIAS which will identify itself as the time zone ID rather than the alias. 
 * Updated the bundled database to 2010m.
 * *TZUpdate* is now faster and a little better organized internally.
 * *TZUpdate* will now detect incorrect aliases and will not generate incorrect output but will rather skip the broken aliases.
 * *TZDB-1.2-100927 released* including the mentioned fixes and updates.

= 17 September 2010 =
 * Added a new logo image to the repository and to the Google project site.

= 16 September 2010 =
 * Fixed two small memory leaks in *TBundledTimeZone*.
 * Renamed _TZDB.dpk_ and _TZDB.dproj_ to _TZDBPK.dpk_ and etc. Having the package name equal to an unit name is a really bad thing!
 * Updated wiki pages to reflect the new changes.
 * Fixed some license headers.
 * *TZDB-1.1-100816 released* including the mentioned fixes.

= 15 September 2010 =
 * *TZDB-1.0-100816 released*. The initial version contains the latest _Olson Time Zone Database_.
 * The release is not considered stable yet.