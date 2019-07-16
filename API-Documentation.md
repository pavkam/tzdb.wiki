The entirety of the API surface in TZDB is located in the [TZDB.pas](https://github.com/pavkam/tzdb/blob/master/src/TZDBPK/TZDB.pas) file. There are few type defined in the unit and it is very easy to get started with.

This page lists the types, their methods and their uses.

## `TBundledTimeZone`
```pascal 
constructor Create(const ATimeZoneID: string)
```
> Creates a new instance of this timezone class.
> `ATimeZoneID` is the ID of the timezone to use (ex. _"Europe/Bucharest"_).
> Raises `ETimeZoneInvalid` if the specified ID cannot be found in the bundled database.

```pascal
destructor Destroy; override;
```
> Destroys the current instance.

```pascal
class function KnownTimeZones(const 
    AIncludeAliases: Boolean = False): TArray<string>;
```
> Returns a list of known time zones.
> Set `AIncludeAliases` to `True` to include time zone aliases into the list.
> Returns an array of strings representing the IDs of the known time zones.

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