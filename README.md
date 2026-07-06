# Privacy Policy — SchedYOUall Event View

**Effective date:** July 6, 2026

SchedYOUall Event View is a Chrome extension that shows a live view of your
existing Google Calendar events alongside Google Calendar's own "new event"
page, so you can see your schedule while picking a time for a new event. It
also offers an optional "Block for drive time" feature that creates buffer
events on your calendar before and/or after a new event, which you can undo
with one click. Its single purpose is to help you schedule around your
existing Google Calendar events while creating a new one — nothing else. This
page explains what data the extension accesses, why, and how it's handled.

## What data we access, and why

- **Your Google identity token** — the extension asks Chrome for an OAuth
  token tied to your signed-in Google account, so it can call the Google
  Calendar API on your behalf. It does not see or handle your Google password.
- **The event you're editing on the Google Calendar page** — the extension
  runs on Google Calendar (calendar.google.com) and, on its new-/edit-event
  page, reads the start and end time, title, and location you type into
  Google's own event form. That's what lets the panel line up with the time
  you're choosing and decide when to offer drive-time buffers. This reading
  happens locally in your browser; the only piece that ever leaves the page is
  the event's title, which is copied into the description of a drive-time
  buffer you create — and so is written only to your own calendar.
- **Your calendar list and events** (read access) — used to display your
  existing schedule in the panel while you create a new event.
- **Permission to view and edit your calendar events** — used only for the
  optional "Block for drive time" feature. The Google permission the extension
  requests covers viewing and editing events on your calendars; in practice it
  is used only to create (and delete) the buffer events you explicitly request,
  and only on your primary calendar.
- **A small local preference** — the list of calendars you've toggled to hide
  in the panel. This is stored using Chrome's own sync storage, tied to your
  Chrome profile, so it never leaves Google's and your browser's own
  infrastructure. It contains only the identifiers of the calendars you've
  hidden — no event details. (For your main calendar, that identifier is your
  Google account's email address.)

## How your data is used

Every read and write happens directly between your browser and Google's own
Calendar API. The extension has no server of its own, and it sends your data
to no one else. The only places your data goes are:

- your own Google Calendar, via Google's API (for the events it displays or
  creates), and
- Chrome's own sync storage, for the small show/hide preference described
  above.

## What we don't do

- We never sell your calendar data.
- We never share or transfer it to any third party.
- We never use it for advertising or any purpose beyond showing and managing
  your own schedule as described above.
- We run no remote or third-party code — everything the extension does ships
  inside the extension package itself.

## Data retention

The extension keeps no lasting copy of your calendar data — it doesn't save
your events to disk or to a server of its own (it has none). To avoid tripping
Google's API rate limits, its background worker may briefly hold recently
fetched events and your calendar list in memory for a few minutes; this
temporary cache is never written to storage and is discarded on its own. The
only thing that persists between sessions is your calendar show/hide
preference, which is stored and synced by Chrome itself under your own Google
account, not by us.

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
