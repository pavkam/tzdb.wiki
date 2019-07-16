The entirety of the API surface in TZDB is located in the [TZDB.pas](https://github.com/pavkam/tzdb/blob/master/src/TZDBPK/TZDB.pas) file. There are few type defined in the unit and it is very easy to get started with.

This page lists the types, their methods and their uses.

## `TBundledTimeZone`
```pascal 
constructor Create(const ATimeZoneID: string)
```
> Creates a new instance of this timezone class.
> `ATimeZoneID` is the ID of the timezone to use (ex. _"Europe/Bucharest"_).
> Raises `ETimeZoneInvalid` if the specified ID cannot be found in the bundled database.
> **It is recommended that `GetTimeZone` is used instead of this constructor. The instances will be cached and reused in this case.**

```pascal
destructor Destroy; override;
```
> Destroys the current instance.
> **Do not call this method if the object was obtained through a call to `GetTimeZone`.**

```pascal
class function KnownTimeZones(const 
    AIncludeAliases: Boolean = False): TArray<string>;
```
> Returns a list of known time zones.
> Set `AIncludeAliases` to `True` to include time zone aliases into the list.
> Returns an array of strings representing the IDs of the known time zones.

```pascal
class function GetTimeZoneFromAlias(const AAliasID: string): string;
```
> Returns the time zone name for a given alias.
> The `AAlias` argument is alias to lookup
> Returns the name of the time zone.
> Raises `ETimeZoneInvalid` if the specified alias cannot be found in the bundled database.

```pascal
class function GetTimeZone(const ATimeZoneID: string): TBundledTimeZone;
```
> Returns an instance of this time zone class.
> Argument `ATimeZoneID` is the ID of the timezone to use (ex. _"Europe/Bucharest"_).
> Raises `ETimeZoneInvalid` if the specified ID cannot be found in the bundled database.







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