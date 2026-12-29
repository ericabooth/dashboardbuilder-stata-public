# dashboardbuilder

`dashboardbuilder` builds an interactive HTML dashboard from Stata data. The output is an HTML file that needs no internet connection to view.

Use it when you have a Stata result and want a page that a non-Stata reader can open, filter, and download from, and you do not want to set up a server or write HTML by hand. The panels can be line, bar, and bullet charts or KPI tiles, with hover tooltips and buttons that download a panel as CSV or PNG. You can also add tabs, a "choose a unit" dropdown with a reference value to compare against, callout and source boxes, and a save-as-PDF button. The default theme is neutral.

**Live demo gallery:** https://ericabooth.github.io/dashboardbuilder_Example_Site/

```stata
sysuse census, clear
gen double death_rt = 1000 * death    / pop
gen double marr_rt  = 1000 * marriage / pop
* the reference row: a synthetic "United States" aggregate (no weight on collapse)
preserve
    collapse (sum) pop death marriage (mean) medage
    gen double death_rt = 1000 * death    / pop
    gen double marr_rt  = 1000 * marriage / pop
    gen str28 state = "United States"
    tempfile us
    save `us'
restore
append using `us'

dashboardbuilder init  , title("State explorer") selector(state) refvalue("United States")
dashboardbuilder tab   , name(today) label("Where states stand")
dashboardbuilder panel kpi     , values(pop medage) title("Headline numbers")
* the compare panel wants one row per state x metric
keep state death_rt marr_rt
rename (death_rt marr_rt) (v1 v2)
reshape long v, i(state) j(metric)
label define metric 1 "Deaths per 1,000" 2 "Marriages per 1,000"
label values metric metric
dashboardbuilder panel compare , x(metric) y(v) title("Vital rates vs. the US")
dashboardbuilder build using "state_explorer.html", replace pdf truepdf
```

Treat the dashboard as a starting point that you can edit. The data are stored in the file as JSON, the charts are drawn with plain SVG and JavaScript that you can read, and `EDIT-ME` comments mark the places meant for changes. After a build, Stata prints a receipt that lists what was built and what probably still needs work by hand.

## What it looks like

These images show `dashboardbuilder` output from the example do-files, in the default theme.

**A unit selector with KPI tiles and bars compared with a reference unit's value.**

![The "State explorer" dashboard with Texas chosen in the "Choose a state" dropdown and two tabs (Where states stand, Rankings): three KPI tiles (population 14.2M, median age 28.2, deaths per 1,000 7.6), then a "Vital rates vs. the United States" panel with blue bars for deaths, marriages, and divorces per 1,000 and a black marker on each bar at the United States value, plus CSV, PNG, Save as PDF, and Download PDF buttons.](images/example-state-explorer.png)

This is the `state_explorer` dashboard in [`example_dashboardbuilder.do`](example_dashboardbuilder.do) (help example 2). The reader chooses a state in the dropdown, and the tiles and bars redraw for it. In the `compare` panel, the bars share one scale so that you can compare their lengths, and a `|` marks the reference unit's value. The reference unit is a "United States" row built with `collapse` and `append`, and it is named on `init , selector(state) refvalue("United States")`.

**A trend page split across tabs.**

![The "A century of US life expectancy" dashboard with Overview and Gaps tabs: a line chart of US life expectancy from 1900 to 1999, rising from about 47 to 77 years with a sharp dip in 1918, an interpretation callout, CSV and PNG buttons, a Save as PDF button, and a source footer.](images/example-trend.png)

This is the `lifeexp` dashboard (help example 3): a `panel line` on the Overview tab, with the callout set by `interp()` and the Save as PDF button added by `build , pdf`. The Gaps tab contains two more line panels, one fed a `keep if year >= 1950` subset.

**Another visualization embedded as a panel.**

![A dashboardbuilder dashboard titled "Texas county readiness explorer" with three tabs (Readiness map, Two-variable map, The numbers); the Readiness map tab shows a sparkta2 blue choropleth of all 254 Texas counties with a legend and a reset-zoom control, embedded as a panel inside the dashboard card, with a Save as PDF button floating in the bottom-right corner.](images/example-embedded-map.png)

[`example_dashboardbuilder_map.do`](example_dashboardbuilder_map.do) makes this dashboard. It has two `sparkta2` D3 maps of all 254 Texas counties: the choropleth shown here, and a bivariate (two-variable) map on the next tab. Each map is placed in a card with the `html` panel type and stored inside the dashboard, so there is still only one file to share. The `corner` build option puts the Save as PDF button in the bottom-right corner. You can open this dashboard in the [demo gallery](https://ericabooth.github.io/dashboardbuilder_Example_Site/).

## How it works

Each `panel` call saves a copy of the data in memory at that moment. You prepare the data for one panel with `use`, `collapse`, or `keep if`, add the panel, and then prepare the data for the next one. If you have used `putdocx`, the pattern is similar.

The finished file needs no CDN, external files, or server, except for the optional `truepdf` button described below. You can double-click to open it, attach it to an email, put it on a shared drive, or print it to PDF.

## Example dashboards to start from

Copy the closest dashboard and swap in your data. The first four are in [`example_dashboardbuilder.do`](example_dashboardbuilder.do), and the map example has its own do-file.

- `state_explorer` (help example 2) lets the reader pick a state and redraws the panels for that state against the United States. The same setup works for counties, districts, campuses, or regions with a statewide or peer benchmark. It uses the [selector](#the-selector-the-choose-a-county-pattern) with a `refvalue`.
- `auto_quick` (help example 1) is a page with a bar chart and a table that you can build in a few lines. A small dashboard like this can accompany a data release or a memo, so that readers see the headline numbers and can download the rows as CSV.
- `lifeexp` (help example 3) shows a metric over time, split across tabs. One panel shows only the years from 1950 on (`keep if year>=1950`), which works because each panel stores its own copy of the data.
- `nhanes_bp`, an optional dashboard at the end of the example do-file, summarizes survey microdata. It collapses the data to group means and then charts the groups.
- [`example_dashboardbuilder_map.do`](example_dashboardbuilder_map.do) builds a Texas county choropleth with `sparkta2` and puts it in a dashboard. You can embed any external HTML file in this way with `panel html , file(...)`, for example a saved interactive chart or a page you wrote by hand.

Examples 1 to 3 in `help dashboardbuilder` are shorter versions of the first three dashboards, and example 4 is a short version of the [map script](example_dashboardbuilder_map.do).

## Page layout

From top to bottom, the page has a header (title and subtitle), a controls card (selector dropdown, tab bar, and PDF button), one card per panel (title, interpretation callout, CSV button, chart, legend, and note), a callout box, and a source footer.

## Panel types

| type | what it draws | key options |
|---|---|---|
| `kpi` | big-number tiles (one row of data) | `values(varlist)` |
| `line` | line chart, one line per y variable | `x() y(varlist)` |
| `bar` | vertical bars (labels show the first 12 characters of a category; the tooltip shows it in full) | `x() y()` |
| `hbar` | horizontal bars (rankings) | `x() y()` |
| `compare` | bullet bars with a reference marker, shared scale | `x() y() [ref()]` |
| `table` | plain table (first 500 rows; CSV has all; dates in their display format) | `[vars()]` |
| `html` | embed an external HTML file (e.g. a sparkta2 map) as an `<iframe>` panel, inlined so the dashboard stays one self-contained file | `file() [height()]` |

All types accept `tab() title() note() interp()`. `line`, `bar`, `hbar`, and `compare` also accept `ytitle()`; the other types reject it.

`build using` and `panel html, file()` resolve relative paths against Stata's working directory and expand a leading `~` from `HOME` (`USERPROFILE` on Windows). `build` returns `r(file)` and the scalars `r(ntabs)`, `r(npanels)`, and `r(bytes)`.

## Downloads, tooltips, and opening

Downloads and tooltips are on by default, and they need no CDN or library.

- The CSV button downloads the panel's rows, filtered to the current selection. Turn it off with `nocsv`.
- The PNG button is on the chart panels (`line`, `bar`, `hbar`, and `compare`), which are SVG, so the browser can turn them into an image. The image includes the panel's title, interpretation, legend, and note along with the plot. `kpi` and `table` panels are HTML, which browsers do not let a page export this way (they taint the canvas), so those panels have only the CSV button. Turn off PNG with `nopng`.
- Charts show styled tooltips when the reader hovers over them. Turn them off with `notooltip`.

The PDF buttons are off until you ask for them on `build`:

- `pdf` adds a **Save as PDF** button that uses the browser's print-to-PDF and works offline.
- `truepdf` adds a one-click **Download PDF** button. This button loads `html2pdf.js` from a CDN, so it needs an internet connection, but the rest of the dashboard works without one. When the page is offline, the button shows a message that points to Save as PDF.
- `corner` fixes the PDF buttons in the bottom-right corner of the page and takes them out of the controls card. This helps when a tall embedded map fills the page, as in the county-map example above.

A finished build opens in your default browser. Specify `noopen` to prevent this, for example in batch runs or loops. The command uses `open` on macOS, `start` on Windows, and `xdg-open` on Linux. It detects macOS from `c(machine_type)` as well as `c(os)`, since Stata reports `c(os)` as `Unix` on Apple Silicon Macs.

The receipt also prints clickable `browse` links to the file and its folder. The link text is the full path, so you can click it or copy it. To reopen the last build, type `dashboardbuilder openlast`. To open its folder, type `dashboardbuilder openfolder`. Both work until you run `dashboardbuilder clear` or start another dashboard.

## The selector (the "choose a county" pattern)

With a selector, a reader chooses a county, district, or state from a dropdown and the panels update to show that unit's numbers.

To add one, name the variable that identifies your units on `init`:

```stata
dashboardbuilder init , title("State explorer") selector(state) refvalue("United States")
```

`selector(state)` adds a dropdown listing every value of `state`. When the reader picks one, the panels redraw to show only that unit's rows.

A panel responds to the dropdown only when the data you captured for it contains the selector variable (here, `state`). You control this for each panel, because `panel` copies whatever is in memory when you call it. Keep the `state` column and the panel filters. Drop or rename it and the panel stays fixed, which suits a statewide ranking that should not change with the selection.

On a dashboard with tabs, the dropdown is shown only on tabs that have at least one panel that filters. In the `state_explorer` example, tab 1 ("Where states stand") filters and shows the dropdown, while tab 2 ("Rankings") is fixed and hides it.

`refvalue("United States")` marks one value of the selector as the benchmark. That unit is pinned to the top of the dropdown, drawn as a dashed line on `line` panels, and marked with a `|` on `compare` panels. It is an ordinary row of data that you build yourself: `collapse` your data to a national aggregate, then `append` it back with, say, `state = "United States"`. The `state_explorer` dashboard and `help dashboardbuilder` (example 2) show the full code.

## Install

```stata
ssc install dashboardbuilder
```

To install the development version from this repository instead:

```stata
net install dashboardbuilder, from("https://raw.githubusercontent.com/ericabooth/dashboardbuilder-stata-public/main/") replace
help dashboardbuilder
```

This copies the command, the help file, and the Python engine (`dashboardbuilder.py`) to your adopath. You do not need to change the adopath or `pip install` anything. Run the line again to update.

Neither `ssc install` nor `net install` copies the example scripts. This line puts them, and the county list that the map example uses, in the current folder:

```stata
net get dashboardbuilder, from("https://raw.githubusercontent.com/ericabooth/dashboardbuilder-stata-public/main/") replace
```

Try it:

```stata
do example_dashboardbuilder.do        // builds 3-4 dashboards into ./dashboard_examples/
do example_dashboardbuilder_map.do    // embeds a sparkta2 map in a dashboard (needs sparkta2)
```

## Requirements

- Stata 16 or newer, because the package uses Stata's built-in Python integration.
- A Python 3 that Stata can see. The package uses only the standard library (`json`, `os`, `struct`), so you do not need to install Python packages. `dashboardbuilder init` checks for Python and, if Stata cannot see it, prints the commands that fix it:
  ```stata
  python search
  python set exec /usr/local/bin/python3, permanently    // Mac/Linux
  python set exec C:\Python312\python.exe, permanently   // Windows
  ```
- No other software is needed. The generated HTML runs in any modern browser, offline.

## What the receipt flags

The receipt lists any of these that it finds:

- panels without a title
- x variables that are Stata dates
- panels that embed >2,000 rows (collapse the data first)
- tables with >500 rows
- KPI cards with >6 tiles
- bar charts with >25 categories
- fixed panels on a tab that also has panels that filter
- embedded HTML over 400 KB
- a `refvalue()` that matches no selector value in any panel
- a missing `sourcenote()`
- no `interp()` on any panel

It also prints two reminders after every build: search the file for `EDIT-ME`, and extend `fmtSmart()` for `$`/`%` formatting.

## Files

| file | purpose |
|---|---|
| `dashboardbuilder.ado` | the command and its subcommands |
| `dashboardbuilder.py` | the Python engine that writes the JSON and the HTML; loaded at runtime, standard library only |
| `dashboardbuilder.sthlp` | full help: syntax, options, selector semantics, troubleshooting, examples |
| `example_dashboardbuilder.do` | example dashboards from Stata's own datasets (`auto`, `census`, `uslifeexp`, optional `nhanes2`) |
| `example_dashboardbuilder_map.do` | extended example: embed a `sparkta2` choropleth map via the `html` panel type (needs `sparkta2`) |
| `texas_counties.csv` | 254 Texas county names + FIPS, used by the map example |
| `stata.toc`, `dashboardbuilder.pkg` | files that `net install` reads |

## Notes and limits (v1)

- Everything you capture is embedded in the file, so share the HTML only where you would share the data. Each `panel` call also keeps a copy of its columns in Stata's temporary folder until `dashboardbuilder clear` or the next `init` deletes it.
- The charts are basic. They have no animations, and the number formatter is generic until you extend it for `$` or `%` (search the file for `fmtSmart`).
- A dashboard has one selector, and the reference overlay applies to `line` and `compare` panels.
- Possible additions are scatter panels, per-metric formats, a second reference (peer-median) toggle, and small-count reliability flags.

## Changes

- 1.3.9 (27 Dec 2026): `build using` and `panel html, file()` accept paths that contain a dollar sign. Objects that you define in Python keep their values. A bar below zero has its value under the bar.
- 1.3.8 (27 Dec 2026): Titles, notes, and labels are shown as typed, also when they contain a dollar sign or a backtick. A table shows a year selector without a comma.
- 1.3.7 (27 Dec 2026): Tables show dates in their display format and years without a comma. A value without a label is shown as a number. Selector values that are numbers are listed in number order, line charts cover every x value of the selected unit and the reference unit, and `clear` deletes the panel snapshots.
- 1.3.6 (25 Dec 2026): `panel line` shows its `ytitle()` beside the legend, as the bar and compare panels do.
- 1.3.5 (2 Dec 2026): The controls card is left out when a page has no selector, no tab bar, and no PDF button inside it. With `corner`, the PDF button stays pinned at the bottom right.
- 1.3.4 (12 Nov 2026): Line and bar charts use round axis gridlines (95, 100, 105) and label fractional steps exactly. The x axis shows at most eight labels, and the last point always has one.
- 1.3.3 (9 Nov 2026): `build using` and `panel html, file()` accept paths that start with `~`. `r(ntabs)`, `r(npanels)`, and `r(bytes)` are scalars, the receipt flags a `refvalue()` that matches no selector value, and the reference row in help example 2 is now built from unweighted totals.
- 1.3.2 (9 Nov 2026): Auto-open, `openlast`, and `openfolder` work on Macs with Apple Silicon.

## Companion book

`dashboardbuilder` is used in Chapter 12 of:

Booth, E. A., and E. Teas. January 2027. *Applied Program Evaluation Using Stata:
A Practical Workflow from Data to Deliverables*. Austin, TX: Applied Evidence Press.
<https://ericabooth.github.io/applied-evaluation-stata/>

## License

MIT. Copyright (c) 2026 Eric A. Booth. See `LICENSE`.
