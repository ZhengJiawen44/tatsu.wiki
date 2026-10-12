# PENDING 1: support more caldav providers.
* currently only supports apple calendars, want to support others like google, outlook etc.

UPDATE: now support every calendar except google calendar

# PENDING 2: add fullstack observabillity
* aid in debugging online bugs

# PENDING 3: Misc nice-to-haves
* Browser push notifications and reminders.
* Global Search


# Completed 

1. Right now you cannot create a todo without specifying a start date and end date. ✅
2. Both of these should be optional to follow RFC 5545 more closely.✅
3. support remote to local sync; remote calendars and their event objects needs to be saved to local database. ✅
4. support local to remote; crud operations should update remote and trigger re-sync, do not persist any thing other than objects that were created locally. Local objects that were already created do not get synced to remote.✅
5. when user un-syncs, remove caldav account and all local objects that were tied to remote.✅
6. when user re-syncs, get created, updated, and deleted calendar and calendar objects(events) and update local db.✅
7. VEVENT is to be mirrored to local todo table. VTODO is not currently synced but will be later, the system will be able to work with both VEVENT and VTODO and display them as one object.✅ (VTODO is not supported, only VEVENTS)
8. Options to change timezone.

# Misc Resources
### how to sync to access google caldav api:
https://tsdav.vercel.app/cloud-providers/
https://developers.google.com/identity/protocols/oauth2

### fullstack observability with grafana:
https://grafana.com/docs/grafana-cloud/observe-and-act/monitor-applications/frontend-observability/get-started/instrument-nextjs/
