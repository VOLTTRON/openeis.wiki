# Heat map application


## Introduction


A heat map shows electricity use by time-of-day, across many days.
This shows the extent of daily, weekly, and seasonal load profiles.


## Pseudo-code style 1


**Program plotHeatMap**

```
Get inputs:
  - times, vector of date-times (typically a time-specific format).
  - loads, vector of power data recorded at times (float).

Assume:
  - Data are collected at the same time every day.

Identify the data of interest:
  - Take the last month of data.  This ensures that the data are visually distinct.

Break up the data into rows, each representing one day:
  - Reshape times into an array timesByDay, each of whose rows corresponds
    to one calendar day, with the date increasing in higher-numbered rows.  Use
    the local time zone to determine transitions between days.  Each column of
    timesByDay should correspond to a particular time of day.  Note this may
    require special padding for the first and last rows, if times does not
    start or end exactly at midnight.  If padding is needed, pad with a special
    NAN (not-a-number) indicator.
  - Reshape loads into an array loadsByDay, using the same row breaks and
    row padding as for timesByDay.

Make the heat map:
  - Define a color mapping from a power to a color.  Details include the spectrum
    of colors to be used, the min/max range of the color bar, and bin sizes for
    the color bar.
  - Make a density map, a binned x-y color map with x given by the time-of-day
    in timesByDay, and with y given by the dates in timesByDay.  The color
    of each cell is defined by applying the color mapping to the appropriate
    entry in loadsByDay.

Done.
```


## Pseudo-code style 2


**Program plotHeatMap**

+ Get inputs:
    + `times`, vector of date-times (typically a time-specific format).
    + `loads`, vector of power data recorded at `times` (float).
+ Assume:
    + Data are collected at the same time every day.
+ Identify the data of interest:
    + Take the last month of data.
      This ensures that the data are visually distinct.
+ Break up the data into rows, each representing one day:
    + Reshape `times` into an array `timesByDay`.
      Each row of `timesByDay` corresponds to one calendar day, with the date increasing in higher-numbered rows.
      Use the local time zone to determine transitions between days.
      Each column of `timesByDay` should correspond to a particular time of day.
      Note this may require special padding for the first and last rows, if `times` does not start or end exactly at midnight.
      If padding is needed, pad with a special `NAN` (not-a-number) indicator.
    + Reshape `loads` into an array `loadsByDay`, using the same row breaks and row padding as for `timesByDay`.
+ Make the heat map:
    + Define a color mapping from a power to a color.
      Details include the spectrum of colors to be used, the min/max range of the color bar, and bin sizes for the color bar.
    + Make a density map, a binned `x-y` color map.
      Take `x` as the time-of-day in `timesByDay`.
      Take `y` as the dates in `timesByDay`.
      The color of each cell is defined by applying the color mapping to the appropriate entry in `loadsByDay`.
+ Done.
