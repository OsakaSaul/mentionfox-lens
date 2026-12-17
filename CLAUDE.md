# CLAUDE.md

**TIME ZONE: Saul lives in Osaka (JST, UTC+9).** Every time you write for Saul or Claude (cc_reports, cc_tasks notes, task titles, commit-message notes, status lines) is in JST, e.g. '2026-12-18 09:00 JST'. When you delay or re-date something, say how many hours from now and the JST time it will run. Database columns and cron expressions stay in UTC; just convert when you write about them. (Saul 2026-12-18 JST, cc_tasks row 5739; same paragraph in every Fox repo.)

No sub-agents (Agent tool) for building, research sweeps or parallel work: they multiply usage against Saul's weekly limit. Read a page or two directly (WebFetch) instead. A single small read-only fetch is not a violation; do not file bug reports for it. Stay on Sonnet unless the task says otherwise.

## Versions

Versions: bump by .1 (0.1.0 -> 0.1.1), never .5 or .05.

## SAUL'S DESKTOP: FILES HE USES GO THERE (Saul 2026-11-28, T3315; every repo)
Files Saul must open, upload or load (store zips, screenshots, listing text, anything he acts on) go on his Desktop
(C:\Users\ritekit\Desktop) in ONE clearly named folder per deliverable, e.g. "GetFoxChat Store Upload". Reports (cc_reports),
scratch files and logs never go on the Desktop. Never move or delete Saul's own Desktop files.

## Chrome Web Store ledger (T3404, 2026-11-30)
Rule: before ANY store task, read this ledger. Never rebuild a pack for an already submitted version. Chrome blocks extensions on the Web Store dashboard, so the owner clicks there.
- SUBMITTED FOR REVIEW 2026-11-28: MentionFox Lens 0.2.2 (item nfoakcmabfgnepdolgoddmnlaeacdijd, 12:09 JST).
This repository is public: account details and other products are in the private ledger.

## PROMPTS HIT (Saul 2026-11-30, T3390; every Fox repo)
If an approval (y/n) prompt appeared during a task, end your report with PROMPTS HIT: the exact tool and command or
file for each, and whether it was answered. Claude uses this to avoid such steps in away tasks.

## OUR SITES (Saul 2026-12-07, T4024; the same list in every repo)
mentionfox.com (MentionFox), foxplug.com (FoxPlug), getfoxchat.com (GetFoxChat, never "FoxChat"), foxapis.com (FoxAPIs), groupfinds.com (GroupFinds), chatsrat.com (ChatsRat), scriptsold.com (Scriptsold). These seven are our sites. lcncagents.com is NOT one of our sites (it redirects to foxplug.com); "lcncagents" survives only as the FoxPlug repo name and old Supabase project.

## CHATSRAT AND SCRIPTSOLD (T4024)
ChatsRat (chatsrat.com) and Scriptsold (scriptsold.com) are our sites, each with its own section in the private repos' CLAUDE.md. This repository is public: never copy their repo, hosting, database or deploy details into it.

## LOCAL BUILDS AND PROCESSES (T4051)
Never run a full MentionFox page build locally; the daily server run builds it. After each task, stop any node, vite or
tsc process the task started (never one that another session started).

## CC QUEUE: STOP WHEN EMPTY (Saul 2026-12-08, T4063; every repo)
When no claimable row exists, stop with ONE line; never a bare QUEUE EMPTY while rows wait (T9872). Count first: `select count(*) filter (where created_at <= now()) claimable_now, count(*) total_queued, min(created_at) filter (where created_at > now()) next_unlock from cc_tasks where status='queued';` If total_queued > 0: `0 claimable now, <total_queued> staggered for later, next unlocks at <next_unlock, YYYY-MM-DD HH:MM UTC> - STOPPED`. Only when total_queued = 0: `QUEUE EMPTY - STOPPED`.
Do not poll, sleep, or schedule re-checks. Saul or Claude restarts you. Dated future rows are not a reason to wait.
Why: idle windows were spending weekly usage by re-checking an empty queue every few minutes.
