# Vodoo v0.5.2

Manager Projects: account-scoped register of Odoo contract projects, inline editing and editable project cards, shared common-name suggestions, native option tabs with color previews/randomization, persistent filters/sort, task detail and aggregate hours. New projects default to Ongoing and Medium. Progress is intentionally uncalculated pending the developer's formula.

Vodoo is a Windows desktop application for organizing Odoo projects,
confirmed employee and team timesheets, working-time attendance analysis,
and locally recorded computer activity. It uses the authenticated Odoo
account's own permissions.

## Manager Projects

Projects appears before External Sheet. Open **Tasks Matrix** next to Project Options.
The first template contains 40 tasks and four teams from the supplied workbook.
Edit categories and sub tasks directly. Double-click Notes for a larger editor.
Use R for the team doing the work, A for the reviewer, C for teams consulted,
I for teams to inform after completion and NR for unrelated teams. These are
planning labels. They do not send notifications or assign Odoo users.

Hold **Ctrl** and scroll over the matrix to zoom from 50% to 200%. Click the
percentage beside the legend to return to 100%. Each window opens at 100%.

Select a row and use **Main ↑** or **Main ↓** to move the whole category.
Use **Sub ↑** or **Sub ↓** to move just that row among its siblings.
These commands are also on the row's right-click menu. Choose **Save template**
to make the order the default for project cards. Reordering alone makes no Odoo changes.

Select a row and choose **Main color** to change its category. Click a role
in the legend to change its color. **Rename team** preserves saved card roles.
The workbook defines red R, green A, amber C and blue I. NR starts grey.

**Save template** reviews changes for the connected account. New tasks can
go to all eligible projects, selected projects or none. Right-click a row
and choose **Add this to odoo Projects** to search projects missing that
parent task. This command works independently of saving template edits.

For a rename or removal, choose whether to update active Odoo parent tasks
matching the previous full title, ignoring case and surrounding spaces.
This includes manually created matches. Review the project names and IDs
before confirming. A denied deletion can archive the task instead. Check
recorded hours and child tasks first. Local changes save before remote writes.
A failed batch stops and lists completed, unconfirmed and skipped changes.
Check Odoo before retrying. Closing the window cannot roll back confirmed writes.

For each responsibility change, update all matching projects, only teams
still using the previous level, or none. This choice applies to existing
matching tasks. New tasks inherit the saved template. Cards list matches
in template order. Extra sub tasks follow the last listed sibling under their
main task. Unknown categories follow all template categories. Unmatched names use white cells, or a random category
color for names in the form `Main Task: Sub Task`. Blue headers identify Odoo data. Green headers
identify editable team roles and the far-right Notes column. Each task starts
with its matrix roles or NR if unmatched. Task notes start blank.
Choose **Save project** to keep these edits locally for this project and task.
Cancel discards drafts. The shared matrix stays unchanged.

Click a task header to sort and click again to reverse. Right-click to filter. Filters combine across columns.
**Restore template order and clear filters** also resets stage and zero-hour filters.
In the register, Stage appears immediately before Scope Scale.

Use **Project Options → Stages** to edit the six default project LOD choices.
The register, project card and Excel use this local value. The task stage filter
uses Odoo stages. Hide zero hours keeps unknown hours visible.

Select tasks with Ctrl or Shift and right-click a selected row. Check the confirmation
before applying changes. Rename gives every selected task the same name.
**Assign to** lists Me and direct reports, even when reports exclude you.
Checked people are assigned to every selected task. A mixed box means only
some tasks have that assignee. Check or clear a box to apply that choice to
the selection. Untouched people, including anyone outside the team, keep
their assignments. Reset restores the original checks. **Remove assignee**
can also remove an existing assignee outside the team.
Archive and Delete apply to the selection. Delete stays disabled if Vodoo cannot
confirm permission. Confirmed Odoo changes take effect immediately and closing
the card does not undo them. If a request times out, inspect Odoo before retrying.

Manager → Projects → Excel exports the current visible rows and columns in display order.
Detailed Export adds linked project-code cards with Odoo-visible tasks, stages,
employee hours, entry counts and first/last dates. Tasks are listed by total hours
across employees, highest first. Time without a task appears separately at the end. Excel lists use the current
project options. Pick one software value or type several separated by semicolons.
Specific sorting applies levels from top to bottom. Clear Use specific sorting
and click Apply to restore the single-column controls. Edit unlocked cells on Projects, using
existing option names and semicolon-separated software names. Use Import Excel changes
on the original Windows profile and account to review and apply local metadata edits.
Keep the original headers and rows intact. A hidden row key and local snapshot under
ProjectRegister/Excel match edits to the exported project. Deleting that snapshot
prevents further imports of that workbook. Odoo project data stays read-only.

**Runtime support:** Vodoo still targets .NET 8, whose Microsoft
support ended November 10, 2026. A separately qualified supported-LTS
migration is required.

## Connect to Odoo

Choose **Connect to Odoo** and enter your own endpoint and credentials.
Odoo 19+ uses JSON-2 with an HTTPS URL and API key; Odoo 16–18 uses XML-RPC
with database, login and API key. The application offers an illustrated
**How to get** API-key guide. The optional remembered connection stores
credentials in Windows Credential Manager, not in ordinary preferences JSON.

Manager task actions use the connected Odoo account's access rights.

## Employee mode

**Project View** lets you browse accessible Odoo projects, filter and search
tasks, navigate subtasks and maintain favorites.

Excel exports open the destination folder after saving.

**Timesheet** supports By Day, By Week and By Month.
In By Week or By Month, use **Copy last week tasks** or **Copy last month tasks**
to add missing eligible project/task pairs from the preceding reporting period.
Copied rows are empty and specific to the selected period. Undo removes the batch.
No hours or descriptions are copied. Enter time and confirm it separately.
 The selected display
mode is remembered. Options > Month End defaults to End of Calendar Month.
Manual accepts a closing day from 1 to 30; the reporting month runs from
the day after the previous closing date through the current closing date,
clamped to the last available day in short months. The month is named
by its closing date. Employee/Manager timesheet, attendance, analysis and
analysis Excel exports use the same period; Day and Week are unchanged.
Draft new time, edit existing entries, or remove entries,
then explicitly **Confirm To Odoo**. In the Day description cell and the
Week/Month entry editor, type any part of an activity description to see
historical predictions for the selected task. Click a prediction or press
Ctrl+1–5 to insert it; ordinary free-text entry remains available.
Project and Task selectors filter their visible results by any part of the name.
Use click or Up/Down + Enter to select, Page Up/Down to browse results,
and F4 or Alt+Down to show all available names. Tasks remain scoped to the chosen project.
Click outside or press Escape to cancel an unselected Project/Task search;
new cells stay blank/unassigned and an existing selection is preserved.
Only matching choices appear in the dropdown, without an instruction row. Review an uncertain write in Odoo before
resubmitting, to avoid duplicates. Week/Month date headers support copying
recorded time between dates and marking an account-local Day Off or Official
Holiday.

**Analysis** reads confirmed Odoo hours by project and date. It displays
working hours, 8-hour daily targets, day-offs measured in **days**, leave
permissions in hours, and overtime in hours.

The **By Project** and **By Task** tabs offer expandable parent/child
breakdowns: double-click a project to inspect its tasks or a task to see
its contributing projects. The displayed totals use confirmed Odoo
entries; expanding children does not double-count parent totals.
Use **Export Excel** to produce a separately editable chart and
attendance/timesheet workbook. Every export asks whether to group by
Project or Task.

## Manager mode

Use the **Employee / Manager** selector above the main workspace. Manager
access is granted only after Odoo verifies that the authenticated account
has at least one genuine direct report. There is no unrestricted lookup
of other users or offline promotion to Manager privileges.

Manager Timesheet displays a shared Week/Month calendar, separate
project-only tables for each authorized member and a colored daily-total
row for every member. Manager Analysis includes per-member and overall
attendance metrics, team project charts and Excel export.

**Include myself in the team** is an optional setting for authorized
managers; it is not a way for employees without reports to enter Manager mode.
The application's access checks still follow Odoo permissions.

**External Sheet** lets an authorized Manager manually import an encrypted
productive-time export (`.vds`) shared by an employee. Choose **Import
encrypted file**, then provide the shared passphrase. An import is
stored locally under the currently connected manager account; it does
not upload data to Odoo. Select an imported day and use **Delete selected**
to remove it from the local Manager list after confirmation. Delete
also works when there is only one import; the original encrypted `.vds`
file remains on disk. Employee recordings and Manager imports are not
automatically synchronized between devices.

## Attendance policy

The normal target is **8 hours per eligible workday**. Fridays, Saturdays
and locally marked Official Holidays have zero target. All confirmed hours
recorded on one of these exempt days count as **overtime**.

On other eligible days, time over 8 hours counts as overtime. Missing up to
2.5 hours is a Leave Permission. A deficit greater than 2.5 and up to 4
hours is half a day off (0.5 days); more than 4 hours is one day off.
A manually marked full day off counts as one day, while keeping any
confirmed Odoo time separately as worked time.

Attendance classification includes a grace window for late entry:
By Week excludes the current and immediately previous day;
By Month excludes the current and previous two days.
Friday/Saturday and Official Holiday classifications remain exempt.

Timesheet day totals use these colors: green for exactly 8 hours,
bright yellow (`#FFFF00`) for weekday overtime, orange from 6.5 to
under 8 hours, red from 4.5 to under 6.5, and dimmed below 4.5.
Weekends and Official Holidays are dark blue even if recorded time
on those dates counts as overtime.

**Day-off and permission credits are local analysis calculations;** they
are not Odoo leave approvals or automatically submitted timesheet entries.
Official Holiday marks are account-local settings and are **not**
automatically synchronized between computers or employees.

## Excel exports

Employee and Manager reports export **five worksheets** in this order:

1. **Analysis Report:** native editable horizontal bar chart and confirmed
   hours summary. Manager series show separately colored team-member
   contributions and per-member attendance totals.
2. **Breakdown Report:** native horizontal child-contribution chart grouped
   under parent projects or tasks. Manager child bars are stacked by team
   member, and parent headings display their cumulative hours without
   creating duplicate parent bars.
3. **Full Detail:** individual project/task contribution tables, with
   member detail in Manager reports.
4. **Attendance:** Week/Month Timesheet-style date matrix with employee
   or team attendance, targets, day offs, permissions and overtime.
5. **Chart Data:** linked source values for the editable Analysis chart.

Every Excel export prompts for **By Project** or **By Task**, independently
of which Analysis tab is currently selected. Both native chart legends
are placed **above** the plotted bars; workbook titles are merged and
the source sheet values remain editable. Reports contain confirmed
Odoo hours only, not unsent drafts. The Analysis Report is configured
for A4 landscape printing.

**Excel validation notice:** A vertical alignment shift between child
captions and horizontal bars was reported during private testing.
The latest source removes synthetic spacer categories and restores
centered native axis labels, but there is no confirmed successful
desktop Excel or PDF retest. Check bar-label alignment and exported
print views before relying on Breakdown Report for formal deliverables.

## Recording sessions, productivity and privacy

Recording creates a new **work session** on the first start.
The session header places **Session started** and **Session ended**
side by side on the **left**, without a large empty gap. A session
with no final end timestamp displays exactly **Ongoing**.
A temporarily stopped, resumable session displays **Paused at** its
stop time; a finalized session shows its recorded end time.

The **Show collective day work** checkbox replaces the former
All days' sessions tree. OFF: show only one-day session tabs for
sittings containing **60 minutes or more of actually recorded time**
(exactly 60 minutes qualifies). Sessions below one hour are not
shown individually, and none of their time is eligible for new Odoo
conversions.

ON: ignore individual sessions and show the **entire selected day**
in the table, Pie Chart, Stacked Bars and CSV export. Under-hour
sessions are totaled in one non-productive **Idle time / Sessions
under 1 hour** row. This temporary view does not delete or edit
the underlying session records, task history, conversion states
or pending Odoo writes. Excel productive export offers only qualifying
individual sessions. The checkbox remains visible and can be
unchecked while collective-day work is displayed; only the session
tabs disappear. The preference is saved per account, defaults OFF
and does not inherit the old all-days preference.

**Calendar context menu:** Right-click a date in Recording Calendar
(or press the keyboard context-menu key on the selected date) and
choose **Clear day recordings...**. The action applies to the date
clicked, not another currently selected date. It requires typing
`CLEAR` and safely archives local activity rather than deleting it.
Cleared days are recoverable under **Options > Restore recording day**.
Days without recorded activity, dates with pending Odoo conversions
and the currently active recording day cannot be cleared until
those conditions are resolved. No other days or Odoo entries are
modified.

**Historical recordings:** On first opening the Recording tab, Vodoo
migrates older account-local ActivityHistory.json entries into sessions.
It reads existing local Vodoo recording/project diagnostic log timestamps
to identify verified recording start/stop windows. Surviving individually
timed task entries can also reveal distinct sittings separated by at least
45 minutes when log files are missing. Earlier cumulative app/day records
sometimes span multiple sittings without retaining their individual
timeline; those are kept *intact* in clearly identified historical
combined sessions. Vodoo never invents splits or reallocates Odoo time.
The original pre-migration history is preserved under a dated local
backup, and the new session IDs are retained across restarts. This
migration does not upload diagnostic logs or recorded activity.

**Viewing and actions:** With collective mode OFF, table, charts, CSV and
Odoo actions use the selected qualifying session. With it ON, they
show the selected calendar day; Odoo conversions still exclude
short-session work. Excel workbook export lists qualifying sessions
as separate worksheets. The Manager `.vds` format remains day-scoped.

Idle rules are evaluated on each recording tick:
- 30 seconds with no mouse cursor movement;
- 60 seconds without a click/keystroke AND without scrolling;
- 120 seconds without click/keystroke, after recording has run 120
  seconds (even when scrolling or cursor movement continues).

Any of these rules marks the sample idle. A continuous idle stretch
shorter than 45 minutes stays recorded as non-productive. At **45
continuous idle minutes since the last recorded work**, the ENTIRE
trailing idle stretch is removed and the current session ends at its
last recorded work. Work or a verified active meeting starts a new session
after that cutoff. Confirmed background calls retain their priority.

**Stop / exit / reopen:** Stopping recording or actually exiting Vodoo
temporarily pauses the sitting. If recording resumes (including after
Vodoo restarts) **less than 45 minutes after the last recorded work**
and still on the same local date, it keeps the **same session ID and
original start time**. The time between the stop/exit and restart is
counted as non-productive idle. If 45 minutes or more have elapsed
since the last recorded work, the previous sitting ends at the last
recorded work, any trailing idle time is excluded, and Vodoo starts
a **new session**. Merely minimizing the window into the system tray
does not stop the recorder. Restored historic reconstructed sittings
are never reopened or modified. A session does not continue across
a local midnight boundary.

Ordinary applications require five cumulative minutes of recorded
activity before qualifying as productive. Short tasks are merely
grouped in the Table under Various Tasks; users can mark specific apps
or tasks non-productive and choose Show all tasks. The Stacked Bars
time-display filter has been removed: **Pie Chart and Stacked Bars**
now use the same full productive data without hiding short productive
tasks.

**Export Productive Time** opens a session checklist. Select sessions
and export **Excel (.xlsx)**: each checked session gets an individual
worksheet with session timestamps and productive application/task time.
Excel sheet names use a valid `dd-MM-yy Session N` format (Excel
prohibits the brackets and slash used in the on-screen tab names).
The encrypted `.vds` export route remains available in that dialog
for secure Manager External Sheet imports; `.vds` is still day-scoped.

Activity history stores foreground app/window titles and timing, not
keystrokes or screenshot contents. Information may include sensitive
project/document names. Local account-scoped session metadata and
recordings remain on the Windows user's computer. Preferences can
disable recording when the application is open or in the tray.

## Window controls and updates

Options include theme, hours format, Windows startup, close-to-tray, recording and automatic-update preferences. The tray menu restores or explicitly exits the application.
