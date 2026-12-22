# Changelog

## 0.4.0a1

- Add Alliance Auth 6 integration support alongside AA 5 and use the menu hook from `allianceauth.menu`.
- Allow workers to start with only `httpx2` installed. Keep retry handling for both django-esi transports.
- Test AA 5.6.0, 5.7.1 and 6.0.0a2 with SDE 0.2 and 2.0, including menu permissions, ESI
  faction IDs, SDE lookups and Discord Proxy embeds.
- Keep existing incursion history, notification queues and schema. No Incursion Status migration is needed.

## 0.3.4

- Support django-eveonline-sde 2.0.0 while retaining compatibility with 0.2.0.
- Declare the directly imported httpx dependency for installations using SDE 2 and django-esi 10.
- Test both SDE versions, including localized map names and English incursion-role matching.
- Document SDE 2 migrations, the initial data reload, and hourly update checks.

## 0.3.3

- Support django-esi 10.x while retaining compatibility with 9.x.
- Recognize httpx2 transport errors so ESI outages still preserve data and back off.

## 0.3.2

- Resolve and display the SDE region name in the incursion card header.

## 0.3.1

- Add the systems shown in the supplied incursion screenshots to the bundled layout.
- Remove the attacking faction and incursion type fields from the page display.

## 0.3.0

- Colour incursion state badges by established, mobilizing, and withdrawing state.
- Use django-eveonline-sde/modeltranslation for map names and security status.
- Bundle the incursion layout CSV, label site roles, and display Headquarters.

## 0.2.0

## 0.1.0

- Add a permission-gated Incursion Status page.
- Poll the public ESI `GetIncursions` operation through Celery every five minutes.
- Store current incursion state and append-only appeared, updated, and ended history.
- Resolve constellation, faction, staging-system, and infested-system names through ESI.
