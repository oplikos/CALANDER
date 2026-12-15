# Hanging Calendar Customizer

Create a top-bound, photo-and-calendar wall calendar in either A4 Portrait or A4 Landscape format. The calendar supports selectable years, holidays, RDOs, paydays, birthdays, custom dates, colors, monthly photos, and photo captions.

## Files in This Folder

| File | Purpose |
|---|---|
| `calendar_setup_index.html` | Start here. Select the year, holidays, schedules, theme, and page orientation. |
| `2027_hanging_calendar_editable.html` | Portrait A4 calendar. The filename remains the same, but the calendar year is selected in the setup page. |
| `2027_hanging_calendar_landscape_editable.html` | Landscape A4 calendar. The filename remains the same, but the calendar year is selected in the setup page. |

Keep all three HTML files in the same folder. Open `calendar_setup_index.html` in a modern browser such as Chrome or Microsoft Edge.

## Quick Start

1. Extract the ZIP file to a local folder.
2. Open `calendar_setup_index.html`.
3. Enter the calendar year, such as `2027`, `2028`, or `2029`.
4. Select holiday countries, work/pay schedules, birthdays, custom dates, a theme, and the back-photo rotation option.
5. Select **Open Portrait Calendar** or **Open Landscape Calendar**.
6. Add monthly photos and captions.
7. Select **Print calendar** when ready.

> **Important:** Open the calendar from the setup page. The setup page passes the selected year, theme, holiday countries, schedules, birthdays, and custom events to the calendar.

## Photo and Printed-Page Order

This is a top-bound flip calendar. It uses 13 physical A4 sheets / 26 printed sides:

| Physical sheet | Front | Back |
|---|---|---|
| 1 | January photo | Blank |
| 2 | January calendar | February photo, rotated 180° |
| 3 | February calendar | March photo, rotated 180° |
| 4 | March calendar | April photo, rotated 180° |
| … | Continue the same pattern | Continue the same pattern |
| 12 | November calendar | December photo, rotated 180° |
| 13 | December calendar | Blank |

When the January calendar sheet is flipped upward, the February photo is visible above the February calendar. Use the **Back photos: 180° ON/OFF** button in the calendar toolbar to control whether back-side photos are rotated. The default is **ON** for this top-bound design, and the choice saves locally for the selected calendar year.

## Adding Photos and Captions

### Back-photo rotation

Choose the initial setting in **6. Back photo rotation** on the setup page, or use **Back photos: 180° ON/OFF** in the calendar toolbar:

- **ON**: all photo backs are printed rotated 180 degrees. This is the normal setting for the top-bound flip design.
- **OFF**: all photo backs are printed upright. Use this only if your printer workflow or personal layout preference requires it.

The button updates every photo back at once and saves the setting locally for the selected year. Print one test sheet after changing this setting.

### Add one photo

1. Click the desired month photo area.
2. Choose an image file, or drag an image into that month’s photo area.
3. Click the caption near the bottom of the photo and type your caption.

Captions save automatically while you type.

### Restore photos from one folder

Use **Choose / restore photo folder** in the calendar toolbar.

- **First use:** choose a folder containing your photos. The calendar loads the first 12 image files in alphabetical order as January through December.
- Name photos in month order for predictable results, for example:
  - `01 January.jpg`
  - `02 February.jpg`
  - `03 March.jpg`
  - …
  - `12 December.jpg`
- **Later use:** choose the same folder again. The calendar reads the saved photo names and restores matching photos automatically.

The calendar saves captions and photo names locally in the browser. It does **not** save, upload, or embed your image files permanently.

### Local-folder limitation

Browsers do not allow an HTML file to reopen local image files automatically from an absolute path without user permission. When reopening the calendar, select the photo folder once to restore the saved file-name matches. If a photo is renamed, moved, or deleted, select the new file for that month.

## Calendar Setup Options

### Year

Select a calendar year from **1900 through 2100**. Month layouts, weekday positions, and leap years recalculate automatically.

### Holidays

Select one or more available holiday calendars:

- United States federal holidays
- Armenia (`AM:` labels)
- Lebanon (`LB:` labels)
- Canada
- United Kingdom — England/Wales bank-holiday planning dates
- Germany — national planning dates
- France — national planning dates

Armenia includes **April 24 — `AM: Armenian Genocide Remembrance Day`**.

Holiday calendars are planning aids. Verify local closures, government-declared holidays, regional holidays, and moved workdays before relying on the calendar for leave, duty, travel, or payroll decisions. Lebanon’s Islamic lunar-date holidays are marked provisional for 2027; enter locally confirmed later-year dates under **Other important dates**.

### RDO and Payday Schedules

For each schedule, you can:

- Turn it on or off
- Set its first date
- Set its recurrence interval, such as every 14 days
- Edit the label

The first date may be in an earlier year. This allows a biweekly schedule to continue correctly into future calendar years.

### Birthdays and Anniversaries

Enter one item per line using:

```text
Name, MM-DD
```

Example:

```text
Sarkis, 02-10
Anniversary, 10-03
```

Birthdays recur in the selected calendar year and are labeled `Birthday: Name`.

### Other Important Dates

Enter one item per line using the selected calendar year:

```text
YYYY-MM-DD, Event label
```

Example for a 2028 calendar:

```text
2028-03-12, Appointment
2028-06-01, School starts
```

## Themes

Choose one of four built-in themes:

- **Classic Navy**
- **Forest**
- **Sunset**
- **Slate**

The selected theme changes the toolbar, month headings, weekday header row, weekend color, event markers, photo placeholders, page/screen color, and legend. The calendar toolbar displays the loaded theme after opening from the setup page.

## Printing

Before printing, check the calendar toolbar for a message similar to:

```text
Settings loaded: 2028 | AM, LB | RDO: on | Pay: on | Theme: forest
```

This confirms that the setup selections reached the calendar.

### Portrait

- Paper: **A4 Portrait**
- Print: **Double-sided**
- Duplex setting: **Flip on short edge**

### Landscape

- Paper: **A4 Landscape**
- Print: **Double-sided**
- Duplex setting: **Flip on long edge**

For color themes, enable **Background graphics** or **Print background colors** in the browser print dialog.

Always print one two-sided test sheet before printing the full calendar. Printer drivers vary, and the test confirms the correct top-bound flip direction for your specific printer.

## Troubleshooting

### Theme did not change

- Return to `calendar_setup_index.html`.
- Select a theme.
- Open the calendar using the Portrait or Landscape button.
- Verify the calendar toolbar includes `Theme: classic`, `Theme: forest`, `Theme: sunset`, or `Theme: slate`.

### Holidays, birthdays, or RDO/paydays are missing

- Do not open the calendar HTML file directly.
- Open the setup page first and select the required options.
- Confirm `Settings loaded` appears in the calendar toolbar.
- For custom dates, use the same year selected in the setup page.

### Captions did not reappear after reopening

- Use the same browser profile used to create the captions.
- Do not use private/incognito mode if you want local settings retained.
- Use **Choose / restore photo folder** to reconnect saved photo names to the image files.

### Photos are in the wrong month

- Rename the files so they sort in month order, such as `01 January.jpg` through `12 December.jpg`.
- Select **Clear saved captions** only if you want to clear the local month/photo-name mapping and captions for that year.
- Use the folder picker again, or select a specific month image manually.

## Privacy and Storage

The calendar is designed to run locally in your browser. Calendar setup, caption text, and photo file names are saved in local browser storage for the selected year. Photos are loaded only for the active browser session and are not saved by the calendar itself.
