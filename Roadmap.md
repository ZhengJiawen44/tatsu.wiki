# Sync to a CalDav server (remote to local sync done).
### TLDR:
* Sync to one or more caldav server to manage todos/events from sanity.
* reading material: 
    * https://devguide.calconnect.org/icalendar/
    * https://sabre.io/dav/building-a-caldav-client/
    * https://tsdav.vercel.app/docs/caldav/syncCalendars
* support VEVENT primarily and gradually support VTODO/VJOURNAL.

#Sync Requirements:
6. support google, outlook and other providers.


# Misc nice-to-haves
* Options to change timezone.
* Browser push notifications and reminders.
* Global Search


# Completed 
### Date time separation.
* Right now you cannot create a todo without specifying a start date and end date. ✅
* Both of these should be optional to follow RFC 5545 more closely.✅

### CALDAV sync
1. support remote to local sync; remote calendars and their event objects needs to be saved to local database. ✅
2. support local to remote; crud operations should update remote and trigger re-sync, do not persist any thing other than objects that were created locally. Local objects that were already created do not get synced to remote.✅
3. when user un-syncs, remove caldav account and all local objects that were tied to remote.✅
4. when user re-syncs, get created, updated, and deleted calendar and calendar objects(events) and update local db.✅
5. VEVENT is to be mirrored to local todo table. VTODO is not currently synced but will be later, the system will be able to work with both VEVENT and VTODO and display them as one object.✅ (VTODO is not supported, only VEVENTS)