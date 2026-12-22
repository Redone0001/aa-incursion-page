# Incursion Status for Alliance Auth

A small Alliance Auth app that displays current EVE Online incursions and keeps
an append-only history of meaningful changes.

## Features

- Retrieves the public ESI `GetIncursions` operation every five minutes.
- Uses Alliance Auth's bundled `django-esi` client, HTTP cache, ETags, rate-limit
  handling, and required User-Agent configuration.
- Resolves region, constellation, and system names, security status, and localized display
  text from `django-eveonline-sde`/`modeltranslation`; faction names use ESI.
- Uses the bundled `incursion_layout.csv` to label Vanguard, Assault, and
  Headquarter systems and displays the Headquarter system instead of staging.
- Records appeared, updated, and ended events while avoiding duplicate history
  rows for unchanged responses.
- Displays influence, state, mothership availability, staging system, and infested
  systems on an Alliance Auth Bootstrap 5 page.
- Colours state badges green for established, orange for mobilizing, and red for
  withdrawing. Card borders use the staging system security: green above 0.5,
  orange from 0.0 through 0.5, and red below 0.0.
- Hides both the page and sidebar item unless the user has the
  `incursionstatus.incursion_view` permission.

The app does not need an ESI access token or additional SSO scopes because both ESI
operations are public.

## Requirements

- Alliance Auth 5.x or 6.x. This integration prerelease was tested with
  AA 5.6.0 and 5.7.1 on Django 5.2, and AA 6.0.0a2 on Django 6.1.
- Python 3.10–3.14 for AA 5.6.0 or 3.12–3.14 for AA 5.7.1 and 6.0.0a2.
  The supported SDE releases require Python below 3.15.
- Django EVE Online SDE >=0.2,<3, loaded with `modeltranslation`
  (tested with 0.2.0, 1.0.0 and 2.0.0)
- Django-ESI >=9.4,<11. All three tested Auth versions require django-esi 10.x
  for this app. Its `httpx2` transport works without a separate `httpx` install.
- A working Alliance Auth Celery worker and Celery Beat scheduler

## Installation

For the AA 6 integration test, pin `allianceauth==6.0.0a2` explicitly in the
test environment. An unpinned install can select a stable AA 5 release. Once
Auth, django-esi and the chosen SDE version are installed, install the
integration branch without changing those dependencies. For repeatable tests,
replace the branch name with its full commit SHA.

```shell
source venv/bin/activate
python -m pip install --no-deps 'git+https://github.com/Redone0001/aa-incursion-page.git@codex/aa-v6-integration'
python -m pip check
```

AA 6 changes the primary keys of its EVE models. Incursion Status already
stores ESI faction and map IDs directly and has no foreign keys to those models.
Run Auth's normal migrations. This app adds no migration for the upgrade.

For an editable development installation, run this from the directory containing
the Alliance Auth project and this repository:

```shell
source venv/bin/activate
python -m pip install -e ./aa-incursion-page
```

Add the app and five-minute schedule to your project's `settings/local.py`:

```python
from celery.schedules import crontab

# django-eveonline-sde requires modeltranslation to be first, and provides the
# constellation/system names and security values used by this app.
INSTALLED_APPS = ["modeltranslation", "eve_sde"] + INSTALLED_APPS
INSTALLED_APPS += ["incursionstatus"]

CELERYBEAT_SCHEDULE["incursionstatus_update_incursions"] = {
    "task": "incursionstatus.update_incursions",
    "schedule": crontab(minute="*/5"),
    "apply_offset": True,
}
```

Then initialize the database and static files:

```shell
python manage.py migrate
python manage.py esde_load_sde
python manage.py collectstatic --noinput
```

Keep the SDE data current using its update task as well. SDE 2 recommends hourly
checks because CCP can publish SDE releases outside the daily downtime:

```python
CELERYBEAT_SCHEDULE["eve_sde_check_for_updates"] = {
    "task": "eve_sde.tasks.check_for_sde_updates",
    "schedule": crontab(minute="30"),
}
```

Restart Alliance Auth's Gunicorn, Celery worker, and Celery Beat processes. The first
scheduled update will run within five minutes. To request an immediate first update:

```shell
python manage.py shell -c "from incursionstatus.tasks import update_incursions; update_incursions.delay()"
```

### Upgrading from SDE 0.2.0 to 2.0.0

Version 0.4.0a1 works with both SDE versions. Upgrading Incursion Status does not
require upgrading SDE. To retain your installed SDE version during installation,
pin it explicitly, for example with `django-eveonline-sde==0.2.0` in your Auth
requirements or constraints file.

Before upgrading SDE, verify that every installed Auth app supports the target
version. Back up the database and save the installed package versions and settings.
Pause periodic tasks and stop workers that could update data during the upgrade.
Install Incursion Status 0.4.0a1 together with `django-eveonline-sde==2.0.0`, then run:

```shell
python manage.py migrate
python manage.py esde_load_sde --plan
python manage.py esde_load_sde --full
```

SDE 2.0.0 adds migrations 0037–0040, including duplicate removal and unique
constraints. It defaults to CCP's REST SDE API, and the first REST update reloads
every model. Verify the SDE import status, map names, security, and Headquarters
roles before restarting workers and periodic tasks. Incursion Status requires no
additional migration for this compatibility update.

Rollback after the SDE migrations or reload requires restoring the matching
database backup, package versions, and settings. Reinstalling an older package or
reversing schema migrations does not recover rows removed by duplicate cleanup.

## Access control

In the Alliance Auth admin site, create or choose an AA group/role named
`incursion-view` and grant it this Django permission:

```text
incursionstatus | general | Can view incursion status
```

The permission identifier used by the code is:

```text
incursionstatus.incursion_view
```

Authorized users will see **Incursion Status** in the sidebar at `/incursions/`.

## Data model

- `Incursion` contains the latest state for each constellation. Ended incursions are
  retained with `is_active=False`, so a later recurrence can begin a new active
  period without losing history.
- `IncursionChange` stores a full snapshot and the list of fields that changed for
  each appeared, updated, or ended event.
- `IncursionSyncStatus` stores the most recent attempt, success, change, and ESI
  error for display and operational checks.

Influence changes are recorded exactly as supplied by ESI. Infested-system IDs are
sorted before comparison so a harmless ordering change does not create a false
history event. The CSV layout is matched against the English SDE system names so
it remains stable when modeltranslation serves another locale.

## Testing

```shell
python runtests.py -v 2
```

The tox matrix pins AA 5.6.0, 5.7.1 and 6.0.0a2 on their supported Python
versions with SDE 0.2.0 and 2.0.0. It installs Discord Proxy to test embed
serialization offline. To run the six combinations on Python 3.14, use

```shell
tox -e py314-aa56-sde02,py314-aa56-sde20,py314-aa57-sde02,py314-aa57-sde20,py314-aa6-sde02,py314-aa6-sde20
```

To check formatting and migrations:

```shell
ruff check .
python -m django makemigrations incursionstatus --check --dry-run \
  --settings=testauth.settings.local
```

## ESI compatibility date

The app is pinned to ESI compatibility date `2026-05-19`, matching the tested
Alliance Auth 5.2 ESI generation. Advance the date only after testing the app against
the newer ESI contract.

## License

GPL-3.0-or-later.

## Discord notifications

Install the optional client dependency in the Auth environment:

```shell
python -m pip install 'discordproxy>=1.4,<2'
python manage.py migrate
```

Run a Discord Proxy server following its
[operations guide](https://discordproxy.readthedocs.io/en/latest/operations.html).
The proxy bot needs access to the destination channel and permission to send
messages. To ping a role, that role must be mentionable or the bot must have the
appropriate mention permission.

Add this independent delivery schedule to Auth settings and restart Celery workers
and Beat:

```python
INCURSIONSTATUS_DISCORD_PROXY_TARGET = "localhost:50051"
CELERYBEAT_SCHEDULE["incursionstatus_deliver_notifications"] = {
    "task": "incursionstatus.deliver_notifications",
    "schedule": crontab(minute="*"),
}
```

In **Admin → Incursion Status → Notification rules**, add a rule with:

- A name and enabled switch.
- An exact region name, case-insensitive, matching the name stored by the ESI
  worker (leave blank for all regions).
- A Discord channel ID and optional Discord role ID, copied using Discord's
  Developer Mode.
- A **Ping everyone** checkbox that overrides the role ID with `@everyone`.
  The bot needs the Mention Everyone permission in the destination channel.
  Unchecking it restores the configured role ping for new events.
- Events: spawn, disappearance, phase change, boss availability change, or
  influence change. Spawn and disappearance are enabled by default.

Create separate rules for multiple regions or destinations. Django's normal
notification-rule add/change/delete permissions control who can manage these
settings; the page-view permission alone does not grant administration access.

An incursion stays in its constellation: another location appearing is a new
spawn, and the old location disappearing is a separate event. Recurrence in the
same constellation after disappearance is also a new spawn. Unchanged polls and
map-name/layout enrichment do not trigger notifications. Multiple selected fields
changing in one update produce one message per rule. Influence alerts can be
frequent, so they are off by default.

Rules apply to newly observed events only; existing history is not replayed.
On the first ever synchronization, currently active incursions count as spawns.
Events and their pending messages are saved in one database transaction. Delivery
uses the event's saved location, destination, and role, even if a later event or
rule edit changes them. Disabling a rule pauses its pending messages; deleting it
removes them. Re-enabling resumes pending delivery.

**Notification deliveries** in admin shows message content, attempts, errors, and
delivery time. Each delivery run processes up to 100 pending messages and retries
failures on the next run, independently of ESI availability. Already successful
messages are skipped. Delivery is at least once: a timeout or worker crash after
Discord accepts a message but before the database records success can cause a
duplicate on retry. No live Discord test is sent automatically.


### Notification embeds and expected life

New notifications use an embed with HQ, Status, Region, and Expected Life fields,
plus the event and constellation. Role and everyone pings remain in message
content. Grant the proxy bot **Embed Links** permission in the destination channel.

Expected Life estimates the incursion end using 8 days for established,
3 days for mobilizing, and 1 day for withdrawing. The clock starts when the phase
is first observed, resets on a phase change or a new spawn, and does not reset
on influence, boss, or map changes. Discord displays the estimated deadline as
a relative countdown and local date/time. This is an estimated incursion disappearance time; initial discovery may occur partway through
a phase. Ended incursions show "Ended", missing timestamps show "Unknown", and
elapsed estimates are labelled accordingly.

Migration restores phase timestamps from recorded phase/spawn history where
available. Existing queued plain-text messages retain their original format.
New embeds are saved with the event, so retries cannot pick up another phase's
HQ, state, or lifetime.

### ESI downtime and temporary failures

Timeouts, connection failures, and ESI HTTP 5xx responses retain the last known
incursions and show a temporary-unavailability notice. No disappearance events
are inferred from failed requests. Polling backs off for 5, then 10, then at most
15 minutes between attempts, using the existing five-minute Beat schedule.
Retry state is stored in the database and survives worker restarts. There is no
hard-coded downtime window: outages lasting 30 minutes or longer continue to be
retried without marking a task failed for these temporary errors.

A successful response (including HTTP 304) clears the notice and backoff.
Admin sync status exposes consecutive failures and the next permitted attempt.
Actual attempts happen on the first scheduled poll at or after that time.
Unexpected application errors still fail visibly. Notification delivery continues
independently, and previously queued messages may still be delivered during downtime.
