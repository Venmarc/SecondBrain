---
title: Supabase Free Project Keep-Alive
date: 2026-11-03
status: tested-working-running
verified: 2026-11-03
tags:
  - supabase
  - keep-alive
  - free-project-pausing
  - vps-automation
aliases:
  - Supabase pause prevention
  - Supabase inactivity workaround
---

> **One-line Summary:** Supabase Free keep-alive checks are tested, working, and running on a VPS.

# Supabase Free Project Keep-Alive

## Verified deployment

**Status:** Tested, working, running.
**Verification source:** Victor's confirmation on 2026-11-03.

- VPS cron job created and active.
- Failure reporting configured to `log.md` and email through Himalaya.

## Technique

Use a VPS script to make small, read-only database requests throughout the day. An agent inspects the codebase and selects suitable checks.

- Vary execution times each day. Example: four checks, with one random time in each six-hour UTC window.
- Query the actual remote database through the CLI or application API. Listing projects or account settings is not a database check.
- Read one published record, look up a known indexed ID, or call an existing read-only health-check function.
- Use project-scoped credentials from secure storage. Log success or failure without credentials or returned data.
- Keep application data and database structure unchanged. Dummy writes and migrations are unnecessary.
- Run the scheduler outside Supabase. A job inside a paused database cannot execute.

## Evidence and limits

- Supabase's pausing guide says a few database requests each day are typically enough. Successful user reads and writes also produce activity.
- The deployed job is confirmed operational. Treat inactivity prevention as a best-effort technique, not a guaranteed bypass.
- Random timing is Victor's scheduling preference. There is no established evidence here that it prevents account flags.
- Pro removes inactivity pausing. This technique does not disable Free-plan rules or automatically resume a paused project.

## References

- [Supabase project pausing](https://supabase.com/docs/guides/platform/free-project-pausing)
- [Supabase Cron](https://supabase.com/docs/guides/cron)
- [[03-Resources/Skills/Pre-Launch-Security-Checklist|Database access security]]
