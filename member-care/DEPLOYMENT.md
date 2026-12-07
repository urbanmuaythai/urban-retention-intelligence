# Urban Member Care hosting

Production entry: https://urbanmuaythai.github.io/urban-retention-intelligence/member-care/

Published from the existing app source on branch `codex/coach-outreach`, commit `08ed3e7`.

Build from `coach-app` using Node 22 or later and the locked dependencies:

```powershell
npm ci
npm test
$env:VITE_ENABLE_DEMO = 'false'
npm run build -- --base=/urban-retention-intelligence/member-care/
Remove-Item Env:VITE_ENABLE_DEMO
```

The build requires `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. These are public client configuration, with private access enforced by Supabase Auth, approved staff records and row-level security. Never provide a secret/service-role key to Vite.

Copy only the resulting `dist` contents into this `member-care` folder on the Pages `main` branch. Keep this deployment note. Commit and push to publish. The root report `index.html` is independent and must remain unchanged. Do not copy raw CSVs, private JSON imports, notes, local environment files or source maps into the published folder.

The hosted release supports four-CSV import with an explicit review before saving, stable Contact IDs, complete weekly attendance snapshots and a separate Review category for missing historical/engagement context. Prepared JSON remains under Advanced. Migration `20261027010958_csv_weekly_import.sql` is applied to the connected Supabase project. The database had no member/report records at this release; no supplied member data was auto-imported. Staff sign in using their existing Supabase credentials. See `coach-app/CSV_IMPORT.md` on the source branch for rules, limitations and verification.

Supabase Auth password-reset redirects must allow the exact hosted app URL with `?flow=recovery`. Hosted reset-email delivery and an authenticated cross-device note save require verification with an authorised staff session.

Cutoff correction: a Monday report-week key is distinct from the actual export date. Data as of 27 October 2026 can belong to the week beginning 26 October. Eligibility and rolling attendance use the actual cutoff, history comparisons use cutoffs seven days apart, and validation failures are focused at the top of the import dialog. Migration `20261027012401_csv_export_cutoff.sql` is applied.

Historical summaries: the staff app reads identity-reviewed attendance_baselines from protected Supabase storage and reuses them during later CSV imports. Original weekly dates are visible; archived cutoffs within one day are a labelled fallback. Recent verified engagement context expires after 14 days and must match the membership family. Migration `20261027020548_attendance_baselines.sql` is applied. Private source archives, matching audits, backups and generated member payloads are excluded from this build.

Attendance inspection: bars support hover, keyboard focus and tap with a top-layer tooltip showing the original snapshot date, session count and current risk explanation. The member card also shows a plain-language reason. Missing observations stay unknown, and inspecting a bar does not save or alter notes. Verified with unit tests and mobile browser interaction, including preserving a typed draft.


Attendance stages: eight dated weekly observations now support Early warning, At risk, Disengaged, Long absence and Extended absence, with Monitoring and Needs context for other cases. A separate stage filter complements risk priority. Null history breaks zero runs; archived snapshots are labelled observations. Current report history was expanded in a guarded transaction for 269 cases with unchanged priorities/current counts and both existing outreach events verified unchanged. Unit/integration tests: 44 passed. Mobile browser tests cover Extended absence, filtering, tooltip interactions and preserving draft notes.


Drive pickup: the verified Clubworx Exports folder feeds a separate Codex desktop heartbeat every 30 minutes. It is not a cloud-independent worker: this computer, Codex and the Drive/Supabase connections must remain available. The tested private runner accepts only four fresh configured reports with a common source date within 30 minutes, reuses validated conversion/history, skips duplicates, holds new membership targets and preserves notes through a guarded import. The initial live Drive import matched 269 reviewed cases and retained both existing notes; repeat preparation reported unchanged. The app shows the last Drive import source/time. Direct CSV selection automatically prepares a preview while retaining review before saving. Validation: 48 tests and the production mobile CSV browser flow passed. See scripts/DRIVE_MEMBER_CARE.md on the source branch for the complete operating workflow.


Weekly Reporting (28 October 2026): a read-only sidebar tab shows Red flagged/contacted/no-contact/coverage, priority breakdowns and selectable weekly history using saved reports and authorised notes already loaded by the app. Unique members count once per report week. Contacted means Contacted or Session booked; notes, Handled-only and Exempt-only are excluded from contact evidence. Valid exemptions remain separate; earlier contact does not roll into the next week. Latest saved cohorts are used, so reimports may change totals. No schema changes or live member writes were needed. Verified with 52 automated tests plus local and hosted browser workflows covering empty reports, deduplicated contacts, week switching, Red outreach navigation and mobile layout.


Staff portal (28 October 2026): login opens a separate gym-photo portal with At Risk Members, Cancellations and Suspensions. Daily Numbers was removed. At Risk Members groups outreach, follow-ups, handled/exempt, all risk and Reporting; other modules have separate navigation and return-to-portal controls. The gym photo is the existing supplied clinch workshop image from Downloads, copied unchanged with a CSS overlay. Minimal weekly cancellation/suspension details and the established administrative cancellation exclusion policy are saved privately in the existing report summary; no source member files, policy IDs or raw CSVs are in this build. Existing source week was enriched without modifying risk rows or notes. Cancellations use effective ends Monday through the export cutoff and show notices separately; suspension periods use overlap. Missing details/policy remain unavailable/review. Verification: 56 tests and local/hosted production browser flows, including separate portal layout, positive cancellation display, grouped navigation and responsive screenshots.


Friday–Thursday operational periods (28 October 2026): Cancellations and Suspensions now use inclusive Friday-to-Thursday dates in Brisbane, with a separate period selector and source/records-through dates. The At Risk Monday report key is unchanged. Version 2 operations retains current and prior completed source periods, preserves same-Monday Friday rollovers and deduplicates period keys across reports. A Friday export defaults to the just-completed Thursday period for its selected Monday report week. Monday-only legacy details are refused until rebuilt; the current saved report was rebuilt from hash-matched full CSVs without changing risk cases or notes. Saved automation schedule was verified as ACTIVE Monday/Friday at 09:00 Brisbane; older 30-minute cadence descriptions were incorrect. Export all four reports after Thursday's final class for pickup by Friday's desktop-dependent check; Clubworx export scheduling remains separate. Verified with 59 tests and local/hosted production browser checks for period switching and no cross-week leakage.


Cancellation history release (28 October 2026): selected and previous Friday-Thursday periods, change only for complete periods, up to12 periods of dated export history, and upcoming scheduled cancellations separately from completed ends. Coverage before available source dates is not invented as zero. Current source remains27October; ten available history periods and nine upcoming records were backfilled from hash-matched CSVs without changing risk cases or staff notes. Google-trigger backend is deployed and tested; Google Apps Script one-time authorisation/install is pending. Existing desktop fallback remains Monday and Friday09:00Brisbane until activation is verified. See source scripts/CLOUD_MEMBER_CARE.md.65 automated tests, production build and local/hosted browser checks.


Red rules and attendance history (28 October 2026): Red also flags "Was on target" (met the weekly target in each of the previous three weeks, then 0), "Routine broken" (attended in each of the previous three weeks, then 0) and "No sessions found · last 7 weeks" (missing weeks count as no session found; first-week members stay Review). The import accepts Clubworx UMC 05 Attendance History (246642) as an optional fifth CSV; earlier weekly bars it fully covers are counted from real session dates. Automatic pickup still needs the four core reports and adds UMC 05 only from the same export batch. Existing saved reports change at the next import. Source commit `e7ceeeb` on `codex/coach-outreach`. Verified with 70 automated tests and the production-build mobile CSV browser workflow (mocked Supabase) including a five-file preview. The cloud import function must be redeployed to accept five-file batches.


Five-file database fix (28 October 2026): the database import now accepts the optional UMC 05 file (migration `20261028080000_drive_batch_attendance_history.sql`, applied live). Import banner names five-file batches and the 30-minute Google check. Source commit `de6ceba`.


Installable app (28 October 2026): web app manifest, Urban logo icons (192, 512, maskable 512, Apple 180, favicon) and iPhone home-screen tags. Opens full-screen when added to a phone home screen. Source commit `347066a`.


Phone layout (28 October 2026): no sideways scrolling from 320px; list tables become labelled cards below 760px; section menu and heading actions wrap; compact phone portal with circular icons so all three sections show on one screen. Source commit `409695e`.


Compact phone cards and circle portal (28 October 2026): reach-out members show as short cards that scale with width; phone portal uses three round widgets in one row. Source commit `e5f98ce`.


Minimal phone cards (28 October 2026): member, stage and reason only; priority stripe; status chip after an outcome; tap a card to open the member panel. Source commit `de92ca2`.


Plan exclusions and phone layout (28 October 2026): Kickstarter, Sponsored, Personal Trainer, Class Pass and Trial memberships are skipped at import; compact phone At Risk header, counts and filters; centred phone portal header; app named Urban Muaythai Member Care. Source commit `093700e`.


Download app button (29 October 2026): sign-in page and staff portal show a "Download app" button. It uses the browser's install prompt where available (Chrome/Edge, Android); otherwise it opens step-by-step instructions for iPhone (Safari Share → Add to Home Screen), Android or desktop. Hidden when already opened as an installed app. Source commits `db990ff`, `a357b79` (sign-in card stays within phone width). Verified with 71 automated tests, production build, and browser checks of the button, steps dialog and phone layout.


Phone bottom tabs (29 October 2026): on phones the At Risk section tabs (At Risk, Follow-ups, Handled, All, Reports) sit in a bar fixed to the bottom of the screen, like the NMS; counts show on At Risk and Follow-ups. The Clubworx import and historical-summary notes are no longer shown. Fixed the attendance-stage menu running under the search box and the Fri–Thu period picker spilling out at 320px. Desktop sidebar unchanged. Source commit `8cb6dba`. Verified with 71 automated tests, production build and browser checks at 320, 360 and desktop widths.


Reporting redesign (29 October 2026): the Reporting tab now shows Red and all-priority coverage rings, Flagged / Contacted / Still to reach / Handled tiles, tappable priority bars, Team activity (outcomes, notes, updates per team member), attendance-stage bars and a 12-week Red coverage chart with a week list — no sideways-scrolling tables on phones. Counting rules unchanged. Bottom-tab badges hide at zero. Source commit `b02508e`. Verified with 74 automated tests, production build and the mocked mobile browser workflow.


Cancellations: autopay vs all (1 November 2026): Cancellations are categorised with the Cancellation Analysis sheet's rules. Autopay Adults/Teens/Kids memberships are counted as the weekly KPI; Kickstarters, trials, Short Term, upfronts, casuals/class passes, deposits/part payments and sponsored memberships are listed as Not counted. A cancelled plan whose member still holds another active plan, or whose reason says upgrade/downgrade, is a Membership change and Not counted. The week follows the cancellation date (last day + 1), as in the sheet. The screen shows Autopay cancellations (split Adults/Teens/Kids) and All cancellations, a Category column, and autopay + all in the history and upcoming tables. Categories apply to saved reports at display time; the other-active-plan check uses data saved from the next import. Checked against live Clubworx: 16–22 Oct = 10 autopay, 23–29 Oct = 2, matching Weekly Numbers. Source commit `b93d0e2` on `codex/coach-outreach`. 76 automated tests pass.


Live "Trained since report" (4 November 2026): the At Risk list and member card show a green badge for members who have attended a class since the report date, with the class time and name, read live from the Clubworx Member API by the Edge Function `clubworx-live-attendance` (staff sign-in required; `CLUBWORX_API_KEY` is a Supabase secret). Members are linked once by exact name among current memberships, confirmed by phone, in the server-only table `clubworx_contact_keys`; names shared by two people are never linked. The footer shows the live check time and how many are not linked. Risk rows, notes and imports are unchanged. First real check: 179 of 202 members linked, 29 trained since the 4 Nov report. Source commit `82bbcaa` on `codex/coach-outreach`. 81 automated tests pass.


Publish fix (4 November 2026): the first build of this change (4f8fe98) was made without coach-app/.env.local, so the live app showed "waiting for the Supabase connection" and sign-in was disabled for a few minutes; it was rolled back (af55cd3) and rebuilt with the Supabase URL and publishable key. Check the built bundle contains the project URL before publishing.


Fringe Reach-out (19 November 2026): new portal section next to At Risk, Cancellations and Suspensions, with the same rules as the Monday Pipeline Party sheet. Fringe = at least 1 session in the last 7 days but under the membership's weekly target (unlimited 4, F&F/15-18 3x 3, Teens 2x 2); 0 sessions stay on At Risk; no target = Needs review; Adults vs U18 (15-18, Teens, Kids). Kickstarters, trials, sponsored, PT, class passes, part payments, deposits, Thailand Tour and current suspensions are left out. Staff record the reach-out (method, date, notes); admins tick Admin validation. New table `fringe_outreach` + RPC `save_fringe_outreach` (migration `20261119090000`, applied live, staff-only). Fringe Reporting tab: members per 0/1/2/3/4+ band (Critical/At Risk/Low/Okay/Good), engagement by Combined/Adults/U18, contact coverage, 12 weeks, reporting period. "Message in Clubworx" and "Open Clubworx profile" buttons on Fringe and At Risk. The list is built in every import, including the daily Drive sync (Edge Function `clubworx-drive-import` redeployed; its bundle now follows imports and includes fringe.js and cancellation-category.js); anyone already on the week's list stays on with fresh numbers ("Now on target"). Weeks imported before this release show bands only until the next import. Source commit `4716567` on `codex/coach-outreach`. 92 automated tests pass.

Fringe Top 3 (23 November 2026): the Fringe Reach-out page shows the 3 tracked members with the most sessions in the last 7 days (ties: more sessions in 30 days, then name), with a Message in Clubworx button. Same members and exclusions as the Fringe list. Worked out during each import (stored as import_summary.fringe.top); weeks imported before this release show a note until the next import. Source commit `4bab977` on `codex/coach-outreach`.

Fringe live reach-outs and Top 3 polish (30 November 2026): saved Fringe reach-outs now reach every open Member Care screen straight away over Supabase Realtime (table `fringe_outreach` added to the `supabase_realtime` publication by migration `20261130090000`, applied live; staff-only RLS still applies). Other staff get a toast naming who reached out; an open member card shows a gold "already reached out" notice; saving over someone else's newer entry needs a second click; list rows show who recorded the reach-out. Top 3 cards no longer cut names short; spacing and Needs review rows tidied. Source commits `32f757c`, `078bed8` on `codex/coach-outreach`. 94 automated tests pass.

At Risk live check-in notice (30 November 2026): a teammate's At Risk check-in now pops up on every open screen ("Lena contacted Sam"), and an open member card shows it with their note in a gold notice; opening a card also shows this week's contact by someone else. The list still refreshes live via the existing outreach_events Realtime feed, and the record_outreach revision check still blocks saving over a newer check-in. No database change. Source commit `1590821` on `codex/coach-outreach`. 94 automated tests pass.

Mel's feedback (30 November 2026): At Risk has a new "Watch list · back on a date" outcome; the date the member gave is stored as the follow-up date, shown on the row ("Back on 7 Dec") and in Follow-ups due that day, and counts as contact in reporting (migration `20261130120000_watch_list_outcome.sql`, applied live). Fringe reach-outs now look back 28 days across Fringe weeks and At Risk contacts, so the new Monday list no longer shows recently reached members as missed; the list has 1 / 2 / 3 / 4+ session tabs; sessions show as "2 sessions" with dots and "Unlimited · aim 4+ a week" instead of "2 of 4". Source commit `130072b` on `codex/coach-outreach`. 98 automated tests pass.

Watch list section (1 December 2026): a member tagged Watch list leaves the At Risk reach-out list and the Red count and sits in a new Watch list section (sidebar and phone tab) with "Back on <date>"; a Watch list chip beside Red filters to them. On the back-on date, if still at risk, they return to the reach-out list ("Was due back · check in") and Follow-ups due. Reporting still counts them in that week's flagged cohort and as contacted. App-only, no database change. Source commits `820c5f1`, `d028cea` on `codex/coach-outreach`. 99 automated tests pass.

At Risk filter order (1 December 2026): the priority chips are now All priorities, Watch list, Red, Yellow, Review; the Watch (monitor) chip was removed at the user's request. Members with the Watch priority still show under All priorities. Source commit `dcade85`.

Move to Red / Move to Yellow (3 December 2026): new At Risk outcomes change a member's priority for that report week; a reason of at least 10 characters is required (app and database). The member sorts, filters and is reported under the new priority; row and card show "Moved from <priority>" with who and why. The next report week decides the priority again. Migration `20261203090000_move_priority_outcomes.sql` applied live. Source commit `aa6d419`. 100 automated tests pass.

Who's online (7 December 2026): the sidebar shows "Online now" with each signed-in teammate and the area they're in (At Risk, Fringe Reach-out, Cancellations…), and an open member card shows a green "Harry also has this member open" banner when someone else has the same member open. Uses a private Realtime presence channel `member-care:online` that only staff can join (migration `20261207120000_member_care_presence.sql`, applied live). No tables change. Source commit `e1ace89` on `codex/coach-outreach`. 100 automated tests pass.
