# Settings

`/preferences` (labelled **Settings** in the menu, under My account) holds the
choices each user makes for themselves. Nobody else in the company is affected,
and no permission is needed. The path is not `/settings`, because
`next.config.ts` permanently redirects that one and browsers cache the 308.

Every choice applies at once and is saved in the background. If the save fails,
the page goes back to the previous value and says so.

## What can be set

| Group | Setting | Values |
| --- | --- | --- |
| Appearance | Theme | System (follows the OS), Light, Dark |
| Appearance | Accent color | Violet, Blue, Teal, Rose, Orange |
| Appearance | Text size | Small, Default, Large |
| Readability | Animations | System (follows the OS reduced motion setting), Reduced, Full |
| Readability | Color-blind friendly severity | Okabe-Ito colors for Critical to OK |
| Readability | Easier-to-read font | Verdana, with more space between letters and words |
| Region | Time zone | Automatic (the browser zone) or any IANA zone |
| Region | Home page | Default for the role, or any section the role can open |

Every accent keeps a 4.5:1 contrast with white text in the light theme, and has
a lighter variant in the dark theme.

## How it is applied

The root layout writes the choices as `data-*` attributes on `<html>`
(`data-theme`, `data-accent`, `data-text-size`, `data-motion`,
`data-colorblind`, `data-readable-font`), and `src/app/preferences.css` reads
them. The first paint already matches, with no flash. Printed reports always use
the light theme.

The time zone applies to dates that carry an hour (audit log, sessions, Exposure
Register, reports). Calendar dates, such as the date of a breach, are left as
they are, since shifting them could show the wrong day. With **Automatic**, the
server cannot see the browser zone, so the first render prints UTC and the
browser corrects it.

The home page is checked at every sign-in: if the role can no longer open it,
the user lands on the role default instead.

## Saved views

**Employees** and **Alerts** have a **Save as my default view** button. It keeps
the filters (and the sort, on Employees), and the page opens with them next
time. Setting every filter back to "All" and saving again returns to the default
view.

## Storage

One `UserPreference` row per user who changed something. A user without a row
gets the defaults of `src/lib/preferences/schema.ts`. Stored values are checked
again on every read, so a removed choice falls back to its default. See
[[Database Schema]] and [[API Reference]].

These are display choices only, so changing them needs no step-up and writes no
audit row.
