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

## APPROVAL QUESTIONS: DO IT THE PLAIN WAY (Saul 2026-12-23, row 6413; the same words in every repo)
Approval questions slow us down and kill overnight runs (22 Dec: all four windows stood still for hours). Each kind below has a plain way that does not ask. Use it from the start.
1. Database objects (policies, triggers, functions, tables). First check that the object does not exist (a select on pg_policies, pg_trigger, pg_proc or information_schema), then use a plain "create". To change one, use "create or replace" (functions, views) or "alter policy" / "alter table". Never "drop ... if exists" before a create. Test and scratch rows are marked with an update (is_test, retired, archived), never deleted.
2. One plain command per call. No "&&", ";" or "||" chains, no pipe into a second program, no heredoc, no eval, no inline "python -" or "node -e" that writes files, and never commit, push or deploy in the same call as anything else. Write the file with the Write tool (or a script file in the scratchpad), then run it as its own call.
3. Temporary files and folders. Keep them in the scratchpad or the task's cc-data folder and remove nothing: no rm -rf, rm -f, rmdir, Remove-Item or del on them. The only removals are the node_modules junction and "git worktree remove", done exactly as this file's worktree rule says.
4. Temporary tables in SQL: none. Use a "with" query or a plain select. A big job writes to a real table whose rows are marked is_test or carry a note, and stay.
5. Environment and key files. Never print the environment (env, printenv, set, Get-ChildItem env:). Never read, copy, grep, cat or eval a .env file in a shell command. A script file reads the key inside itself and never prints it.
6. Git. Never force: no push -f / --force, push --delete, git clean, "checkout -- .", or reset --hard. For a clean tree, make a new worktree from origin/main.
7. A CLI that asks "deploy to production?" (supabase functions deploy, wrangler) gets its --yes flag only when the task itself asks for that deploy. Otherwise do not deploy.
8. Testing a database function. Run the whole test in one transaction that ends in ROLLBACK (through the connector: a "do" block whose last line is raise exception with the results), so there are no test rows to clean up. Never plan a test that needs a delete. A rollback does not stop the question: rule 10 holds inside a test too.
9. When a step would ask anyway (removing data, dropping something, or new SQL the connector takes for that), do everything else in the row first and leave that step for last. If the question comes and is not answered, treat it as a no: do NOT run the same change another way or in other words. Put the exact SQL, what it changes and why under NEEDS SAUL, close or park the row, and claim the next one. Nobody answers at night.
10. Words that make the Supabase connector ask, from 36,000 recorded calls: "drop", "delete from" (often, also with a where), and an "update" with no "where". They count anywhere in the SQL: inside a "do" block, inside a function body in a migration, and in a test that rolls back. So write every update with the where that names its rows (where id = ..., where hour = ...), also on a table with one row, and keep ";" out of quoted text in an update, because it can cut the where off. Never add a where that means nothing (where true) to get past the question. "for update", "on conflict do update", "create or replace function" and "revoke" did not ask by themselves.
THE REST. A step that truly deletes, replaces or sends is never disguised, split up or done by another tool to avoid the question, and a refusal or an unanswered question is final. Never wait on a question when Saul is away: skip the step, go on, and put it under NEEDS SAUL with its exact text. Two reports did the same thing another way after a refusal or an unanswered question, which is not allowed: 6302 (rm -rf refused, then Remove-Item) and 6359 (apply_migration unanswered, then the same SQL through execute_sql). Splitting a harmless chain into single commands (rule 2) is the plain way, not a workaround. Change no permission setting, allow list, hook or safety check. If one should change, write the exact line and what it would allow under NEEDS SAUL.
