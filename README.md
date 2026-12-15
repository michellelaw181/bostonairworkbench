# Boston Air Quality

A free, browser-based tool for Community Clean Air Grant groups to check and graph their own air quality sensor data. Johns Hopkins University project with the City of Boston Environment Department, Fall 2026.

## Use it
Double-click `index.html` to open it in Chrome, Edge, Safari or Firefox. No install and no internet needed. Imported files are read on your own computer and never uploaded. Keep `sample-data.js` next to `index.html`; it holds the built-in Columbus Ave sample.

New users: open `quick-start.html` (or `docs/quick-start.pdf`) for a one-page visual guide.

## Features
A three-step bar at the top (load, pick, review) guides first-time users. Each tab opens with a one-line "What am I looking at?" and a "How is this calculated?" note. The Measurement menu applies to every tab, and you can link straight to a tab (for example `index.html#compare`).

- Import one or more Clarity Node-S hourly CSV exports (combined into one record). Malformed rows are skipped and counted instead of stopping the import.
- Timestamps converted from UTC to Boston local time (all exports use Boston time)
- Reference monitors (Clarity `Source Type` = `REFERENCE_SITE`) are marked and listed separately from community sensors
- Sensor names: type a place name per sensor ID, or load a two-column CSV (`Datasource ID`, `Name`). Saved in the browser.
- **Time series**: hourly readings, 24-hour rolling mean (matches Clarity's own rolling column), or daily means, with EPA 2024 PM2.5 AQI color bands
- **Calendar** of daily averages, colored by AQI category for PM2.5; days can be tapped or reached by keyboard
- **Hour of day**: weekdays vs. weekends
- **Scatter**: any two numeric columns, with an optional third column as colour, correlation and best-fit line
- **Compare with reference**: a community sensor vs. a reference monitor, with offset, correlation and a 1:1 plot; plus a **colocation offsets** table found automatically from the coordinates (sensors within 150 m of a reference)
- **Raw vs calibrated**: both lines for one sensor, hours that disagree by more than a set % and minimum gap, and a per-sensor table
- **Summary stats** per sensor: type, date range, coverage, mean, median, 98th percentile, max hourly, max daily mean, days with a PM2.5 daily mean ≥ 35.5 µg/m³
- **QA flags** in plain language, each with "what it means" and "what should I do": Blank reading, Hour reported twice, Stuck at zero (3+ h), Same value for 6+ hours, Sudden one-hour jump, Humid air (uses ambient humidity, or internal sensor humidity when ambient is blank), Raw and calibrated disagree. Nothing is deleted. Sensors that do not report a measurement are labelled "does not report", not flagged as blank.
- Exports: PNG for time series, hour of day, scatter, comparison and raw vs calibrated; CSV for readings with flags, plotted values, calendar, hourly pattern, scatter points, matched hours, colocation offsets, raw vs calibrated and the summary table

`sample-test-file.csv` has problems planted on purpose (a duplicate hour, a spike, blank values, a frozen value, a stuck-at-zero run, humid hours), so you can see every flag fire.
