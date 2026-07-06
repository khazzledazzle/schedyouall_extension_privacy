# Privacy Policy — SchedYOUall Event View

**Effective date:** July 6, 2026

SchedYOUall Event View is a Chrome extension that shows a live view of your
existing Google Calendar events alongside Google Calendar's own "new event"
page, so you can see your schedule while picking a time for a new event. It
also offers an optional "Block for drive time" feature that creates buffer
events on your calendar before and/or after a new event, which you can undo
with one click. This page explains what data the extension accesses, why,
and how it's handled.

## What data we access, and why

- **Your Google identity token** — the extension asks Chrome for an OAuth
  token tied to your signed-in Google account, so it can call the Google
  Calendar API on your behalf. It does not see your Google password.
- **Your calendar list and events** (read access) — used to display your
  existing schedule in the side panel while you create a new event.
- **Write access to your primary calendar** — used only for the optional
  "Block for drive time" feature, which creates (and can delete) buffer
  events you explicitly request.
- **A small local preference** — which calendars you've toggled to show or
  hide in the panel. This is stored using Chrome's own sync storage, tied to
  your Chrome profile — it never leaves Google's and your browser's own
  infrastructure and contains no calendar content, just on/off flags.

## How your data is used

Every read and write happens directly between your browser and Google's own
Calendar API. The extension has no server of its own. It does not transmit,
log, or store your calendar data anywhere except:

- your own Google Calendar, via Google's API (for the events it displays or
  creates), and
- the small local show/hide preference described above.

## What we don't do

- We never sell your calendar data.
- We never share or transfer it to any third party.
- We never use it for advertising or any purpose beyond showing and managing
  your own schedule as described above.
- We run no remote or third-party code — everything the extension does ships
  inside the extension package itself.

## Data retention

The extension does not keep its own copy of your calendar data anywhere — it
reads from and writes to Google Calendar live, each time you use it. The
only thing that persists is your calendar show/hide preference, which is
stored and synced by Chrome itself under your own Google account, not by us.

## Your rights and how to revoke access

You can revoke the extension's access to your Google account at any time,
independent of uninstalling it, at
[myaccount.google.com/permissions](https://myaccount.google.com/permissions).
Uninstalling the extension from Chrome removes it and its local preferences
from your browser.

## Contact

Questions about this policy or how the extension handles your data can be
sent to [mark@koreaccounting.com](mailto:mark@koreaccounting.com).

---
SchedYOUall Event View — Privacy Policy — Effective July 6, 2026
