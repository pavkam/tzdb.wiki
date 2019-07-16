The entirety of the API surface in TZDB is located in the [TZDB.pas](https://github.com/pavkam/tzdb/blob/master/src/TZDBPK/TZDB.pas) file. There are few type defined in the unit and it is very easy to get started with.

This page lists the types, their methods and their uses.

## `TBundledTimeZone`
```pascal 
constructor Create(const ATimeZoneID: string)
```
> Creates a new instance of this timezone class.</summary>
> <param name="ATimeZoneID">The ID of the timezone to use (ex. "Europe/Bucharest").</param>
> <exception cref="TZDB|ETimeZoneInvalid">The specified ID cannot be found in the bundled database

  ///  <summary>Destroys the current instance.</summary>
  destructor Destroy; override;

  ///  <summary>Returns a list of known time zones.</summary>
  ///  <param name="AIncludeAliases">Pass <c>True</c> to include time zone aliases into the list.</param>
  ///  <returns>An array of strings representing the IDs of the known time zones.</returns>
  class function KnownTimeZones(const
    AIncludeAliases: Boolean = False): {$IFDEF SUPPORTS_TARRAY}TArray<string>{$ELSE}TStringDynArray{$ENDIF};

  ///  <summary>Returns a list of known time zone aliases.</summary>
  ///  <returns>An array of strings representing the aliases of the known time zones.</returns>
  class function KnownAliases: {$IFDEF SUPPORTS_TARRAY}TArray<string>{$ELSE}TStringDynArray{$ENDIF};

  ///  <summary>Returns the time zone name for a given alias.</summary>
  ///  <param name="AAlias">The alias to lookup.</param>
  ///  <returns>The name of the time zone, if found.</returns>
  ///  <exception cref="TZDB|ETimeZoneInvalid">The specified alias cannot be found in the bundled database.</exception>
  class function GetTimeZoneFromAlias(const AAliasID: string): string;

  ///  <summary>Returns an instance of this time zone class.</summary>
  ///  <param name="ATimeZoneID">The ID of the timezone to use (ex. "Europe/Bucharest").</param>
  ///  <exception cref="TZDB|ETimeZoneInvalid">The specified ID cannot be found in the bundled database.</exception>
  class function GetTimeZone(const ATimeZoneID: string): TBundledTimeZone;

  ///  <summary>Get the starting date/time of daylight period.</summary>
  ///  <remarks>This function considers the first period of this type and will not work properly for complicated time zones.</remarks>
  ///  <param name="AYear">The year to get data for.</param>
  ///  <returns>The start time of daylight saving period in the local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function DaylightTimeStart(const AYear: Word): TDateTime;

  ///  <summary>Get the starting date/time of standard period.</summary>
  ///  <remarks>This function considers the first period of this type and will not work properly for complicated time zones.</remarks>
  ///  <param name="AYear">The year to get data for.</param>
  ///  <returns>The start date/time of standard period in local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function StandardTimeStart(const AYear: Word): TDateTime;

  ///  <summary>Get the starting date/time of invalid period.</summary>
  ///  <remarks>This function considers the first period of this type and will not work properly for complicated time zones.</remarks>
  ///  <param name="AYear">The year to get data for.</param>
  ///  <returns>The start date/time of invalid period in local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function InvalidTimeStart(const AYear: word): TDateTime;

  ///  <summary>Get the starting date/time of ambiguous period.</summary>
  ///  <remarks>This function considers the first period of this type and will not work properly for complicated time zones.</remarks>
  ///  <param name="AYear">The year to get data for.</param>
  ///  <returns>The start date/time of ambiguous period in local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function AmbiguousTimeStart(const AYear: word): TDateTime;

  ///  <summary>Get the ending date/time of daylight saving period.</summary>
  ///  <remarks>This function considers the first period of this type and will not work properly for complicated time zones.</remarks>
  ///  <param name="AYear">The year to get data for.</param>
  ///  <returns>The end date/time of daylight saving period in local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function DaylightTimeEnd(const AYear: word): TDateTime;

  ///  <summary>Get the ending date/time of standard period.</summary>
  ///  <remarks>This function considers the first period of this type and will not work properly for complicated time zones.</remarks>
  ///  <param name="AYear">The year to get data for.</param>
  ///  <returns>The ending date/time of standard period in local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function StandardTimeEnd(const AYear: word): TDateTime;

  ///  <summary>Get the ending date/time of invalid period.</summary>
  ///  <remarks>This function considers the first period of this type and will not work properly for complicated time zones.</remarks>
  ///  <param name="AYear">The year to get data for.</param>
  ///  <returns>The end date/time of invalid period in local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function InvalidTimeEnd(const AYear: word): TDateTime;

  ///  <summary>Get the ending date/time of ambiguous period.</summary>
  ///  <remarks>This function considers the first period of this type and will not work properly for complicated time zones.</remarks>
  ///  <param name="AYear">The year to get data for.</param>
  ///  <returns>The end date/time of ambiguous period in local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function AmbiguousTimeEnd(const AYear: word): TDateTime;

  ///  <summary>Determines if the timezone has daylight saving period.</summary>
  ///  <param name="AYear">The year to check.</param>
  ///  <returns><c>true</c> if the timezone has daylight saving time in the specified year.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function HasDaylightTime(const AYear: word): Boolean;

  ///  <summary>Converts an UTC date/time to ISO8601 date time string.</summary>
  ///  <param name="ADateTime">The UTC date/time to convert.</param>
  ///  <returns>The ISO8601 date/time string that corresponds to the passed UTC time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified year is not in the bundled database.</exception>
  function ToISO8601Format(const ADateTime: TDateTime): String;

{$IFNDEF SUPPORTS_TTIMEZONE}
  ///  <summary>Generates an abbreviation string for the given local time.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <param name="AForceDaylight">Specify a <c>True</c> value if ambiguous periods should be treated as DST.</param>
  ///  <returns>A string containing the abbreviation.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  ///  <exception cref="TZDB|ELocalTimeInvalid">The specified local time is invalid.</exception>
  function GetAbbreviation(const ADateTime: TDateTime; const AForceDaylight: Boolean = false): string;

  ///  <summary>Generates a diplay string for the given local time.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <param name="AForceDaylight">Specify a <c>True</c> value if ambiguous periods should be treated as DST.</param>
  ///  <returns>A string containing the display name.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  ///  <exception cref="TZDB|ELocalTimeInvalid">The specified local time is invalid.</exception>
  function GetDisplayName(const ADateTime: TDateTime; const AForceDaylight: Boolean = false): string;

  ///  <summary>Returns the type of the local time.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <returns>An enumeration value specifying the type of the local time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  function GetLocalTimeType(const ADateTime: TDateTime): TLocalTimeType; {$IFDEF SUPPORTS_INLINE}inline;{$ENDIF}

  ///  <summary>Checks whether the specified local time is ambiguous.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <returns><c>True</c> if the local time is ambiguous; <c>False</c> otherwise.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  function IsAmbiguousTime(const ADateTime: TDateTime): Boolean; {$IFDEF SUPPORTS_INLINE}inline;{$ENDIF}

  ///  <summary>Checks whether the specified local time is daylight.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <param name="AForceDaylight">Specify a <c>True</c> value if ambiguous periods should be treated as DST.</param>
  ///  <returns><c>True</c> if the local time is ambiguous; <c>False</c> otherwise.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  function IsDaylightTime(const ADateTime: TDateTime; const AForceDaylight: Boolean = false): Boolean;

  ///  <summary>Checks whether the specified local time is invalid.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <returns><c>True</c> if the local time is invalid; <c>False</c> otherwise.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  function IsInvalidTime(const ADateTime: TDateTime): Boolean; {$IFDEF SUPPORTS_INLINE}inline;{$ENDIF}

  ///  <summary>Checks whether the specified local time is standard.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <param name="AForceDaylight">Specify a <c>True</c> value if ambiguous periods should be treated as DST.</param>
  ///  <returns><c>True</c> if the local time is standard; <c>False</c> otherwise.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  function IsStandardTime(const ADateTime: TDateTime; const AForceDaylight: Boolean = false): Boolean;

  ///  <summary>Returns the UTC offset of the given local time.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <param name="AForceDaylight">Specify a <c>True</c> value if ambiguous periods should be treated as DST.</param>
  ///  <returns>The UTC offset of the given local time. Subtract this value from the passed local time to obtain an UTC time.</returns>
  ///  <exception cref="TZDB|ELocalTimeInvalid">The specified local time is invalid.</exception>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  function GetUtcOffset(const ADateTime: TDateTime; const AForceDaylight: Boolean = false):
    {$IFDEF SUPPORTS_TTIMESPAN}TTimeSpan{$ELSE}Int64{$ENDIF}; {$IFDEF SUPPORTS_INLINE}inline;{$ENDIF}

  ///  <summary>Converts an UTC time to a local time.</summary>
  ///  <param name="ADateTime">The UTC time.</param>
  ///  <returns>The local time that corresponds to the passed UTC time.</returns>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  function ToLocalTime(const ADateTime: TDateTime): TDateTime;

  ///  <summary>Converts a local time to an UTC time.</summary>
  ///  <param name="ADateTime">The local time.</param>
  ///  <param name="AForceDaylight">Specify a <c>True</c> value if ambiguous periods should be treated as DST.</param>
  ///  <returns>The UTC time that corresponds to the passed local time.</returns>
  ///  <exception cref="TZDB|ELocalTimeInvalid">The specified local time is invalid.</exception>
  ///  <exception cref="TZDB|EUnknownTimeZoneYear">The specified date/time year is not in the bundled database.</exception>
  function ToUniversalTime(const ADateTime: TDateTime;
    const AForceDaylight: Boolean = false): TDateTime; {$IFDEF SUPPORTS_INLINE}inline;{$ENDIF}

  ///  <summary>Returns the ID of the timezone. An ID is a string that should uniquely identify the timezone.</summary>
  ///  <returns>The ID of the timezone.</returns>
  property ID: string read DoGetID;

  ///  <summary>Returns the current time zone's display name string.</summary>
  ///  <returns>A string containing the display name.</returns>
  property DisplayName: string read GetCurrentDisplayName;

  ///  <summary>Returns the current time zone's abbreviation string.</summary>
  ///  <returns>A string containing the abbreviation.</returns>
  property Abbreviation: string read GetCurrentAbbreviation;

  ///  <summary>Returns the current time zone's UTC offset.</summary>
  ///  <returns>The current UTC offset.</returns>
  property UtcOffset: {$IFDEF SUPPORTS_TTIMESPAN}TTimeSpan{$ELSE}Int64{$ENDIF} read GetCurrentUtcOffset;
{$ENDIF}
end;


## `TLocalTimeType`
> Defines four types that a local date/time type can be in.
* `lttStandard`
  > The local time is in the Standard year period.
* `lttDaylight`
  > The local time is in the DST year period.
* `lttAmbiguous`
  > The local time is in DST -> Standard year period.
* `lttInvalid`
  > The local time is in the Standard -> DST year period.

## `ELocalTimeInvalid`
  > Exception thrown when the passed local time is invalid.
## `ETimeZoneInvalid`
  > Exception type used to signal the caller code that a requested time zone is not present in the bundled database or that its format is invalid.
## `EUnknownTimeZoneYear`
  > Exception type used to signal the caller code that date/time year details are not bundled for the given time zone.