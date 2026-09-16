# SchedYOUall Event Viewer privacy information

Updated September 10, 2026. Covers the standalone SchedYOUall Event Viewer 2.0.10 Chrome extension (item ID kdpgkahckblgcgklpolimacljedhknoi).

## Information used

Event Viewer reads the authorized account's email/identifier, calendar list, default timezone and selected calendars' events. Google Calendar API responses can include event descriptions, locations and organizer/attendee details, including contact details and comments, when the connected account is allowed to see them. These responses are received temporarily in the extension's service worker. The preview uses a reduced event record containing event identifiers, title, start/end, all-day state, calendar name/colors and the extension's drive-block marker; it does not retain descriptions, locations or attendee lists in its event cache.

In Google's event editor, Event Viewer reads the visible event title, dates, times, all-day state and timezone controls to align the preview. It reads the location field's value only to determine whether it is nonempty; that value is not sent to Google or another service by Event Viewer. It checks the visible Calendar account label for mismatch warnings. The Description and Guests controls are inspected for their screen positions when placing the preview; their unsaved text is not read for the preview.

Calendar/account requests go directly from the extension to Google over HTTPS. Event Viewer does not read Gmail, capture screenshots, track browsing history or send content to SchedYOUall's application. Preview event records are cached in memory in the service worker and displayed in the Calendar tab; the renderer also holds them in memory. These preview records are not saved to persistent extension storage. Drive-time Undo records are an exception described below. All executable code ships locally; there is no analytics or external error-reporting service.

## Local storage and retention

Chrome Identity manages OAuth tokens. Event Viewer temporarily uses those tokens in memory to authorize HTTPS requests to Google; it does not write tokens or client secrets into its own storage. chrome.storage.local holds connected account ID/email/timezone, calendar selection, preview setting, optional drive preference, and Undo records. Undo includes event titles/times, primary-calendar event IDs and operation status to reconcile interrupted actions. The extension does not sync this data to other devices.

Disconnect clears the active local connection and cached tokens/events. Account preferences and Undo history remain for reconnect. Uninstalling or clearing extension data removes that local history but does not delete events already saved in Google Calendar.

## Optional writing

Write access is requested when you enable drive time. After your confirmation, Event Viewer immediately creates separate Busy blocks before/after the entered event on the connected primary calendar. The entered event title identifies the blocks. Event Viewer never saves the main event. Undo deletes only its own verified drive-block group. Moving/cancelling the main event does not automatically change the separate blocks.

## Controls and use

In Settings, choose calendars, disable the preview/new drive blocks, undo groups or disconnect. Revoke the Google grant at [Google account connections](https://myaccount.google.com/connections). Workspace administrators may also control access.

Event Viewer does not sell data, use it for advertising, or transfer it to a SchedYOUall backend. Google processes Calendar API traffic under its own terms/policies. Data is used only for the preview, account checks and drive-time features. Use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including Limited Use requirements.

For support or privacy requests, contact mark@koreaccounting.com.
