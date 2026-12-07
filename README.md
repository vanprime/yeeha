# Yeeha user guide

Yeeha adds practical tools to Jira in a browser extension. It uses the Jira session already open
in the browser and stores its working data locally.

## Install

1. Download the latest release.
2. Open `chrome://extensions/` and enable **Developer mode**.
3. Choose **Load unpacked** and select the release folder.
4. Pin Yeeha and open its side panel. On first install, Yeeha settings opens once with these steps.

To update, unzip the new release into the same folder, replacing its files, then select **Reload**
on Yeeha's card in `chrome://extensions/`. Chrome treats a copy in another folder as a separate
extension, without your saved templates and analyses.

Open **Settings** from the Yeeha menu (the Yeeha icon at the top of the side panel), or the extension's options, to reach
**Yeeha settings**. Its sections are General, Jira page enhancements, Projects and Browser storage.

In **General**, set **Start page** to **One-Shot Analysis** to show Project Health when the side
panel opens. It defaults to **Home**. **Check for new versions** defaults to off. For a manual
check, open **Version info** from the Yeeha menu.
**Color scheme** offers Light, Dark, System and Jira. **Jira** (the default) follows the light or dark
mode of the Jira site you last viewed, and behaves like System until you open one.

In **Projects**, set the default delivery targets for work items and epics. They default to
14 days (2 weeks) and 42 days (6 weeks), and each accepts 1 to 365 whole days. The form shows the
weeks equivalent, including remaining days when the value is not an exact number of weeks.

## Available tools

- **Bulk Subtasks** adds several subtasks to a work item in one go.
- **Bulk Archive** previews and archives a selected issue scope.
- **Issue Templates** saves values from a Jira issue and reuses them in Jira's Create dialog.
  New to it? Start with the [Issue templates and snippets walkthrough](issue-templates.md).
- **Epic Audit** saves epic progress, parent and child findings, start dates and inactive epics for the selected projects or teams.
- **One-Shot Analysis** calculates stored Project Health, custom, sprint, and release results.

Supported Jira issue and project pages can also show compact Yeeha widgets. Turn them on or off,
and choose **Show tools as icons**, in **Yeeha settings → Jira page enhancements**.

Every tab of a Jira project shows the Project Health glance next to Jira's team and More actions
(three dots) buttons beside the project name. The Insights stone opens the summary; each work type
icon shows a badge with its new findings, and types without findings are left out. Opening an icon
marks its findings as read (or use **Mark as read** and **Mark as unread** when
reading on open is off), and the badge returns when a new finding appears. Each popover links to
**Show in Jira** and **Show in Project Health**; the refresh icon opens Project Data and reloads
it from Jira, and the info icon shows when the result was updated.

On a board or its Backlog, the glance shows the Project Health of the board's team when exactly one
saved team is built from that board and has Project Data; otherwise it shows the whole space and the
summary says why, for example "2 teams use this board." When the space has teams
with Project Data, the summary's workspace list switches between **Whole space** and those teams. Yeeha
remembers your choice for that project on this site and Jira account and uses it wherever no single
board team decides; on a team's own board, that team is shown first. A workspace you pick stays while the
page is open, also on a team's own board; reloading the page starts again from the board's team. A remembered team that no longer
has Project Data shows the whole space.

In any Insights popover, the refresh icon checks the work item in Jira again, and affected work items
list their type, summary and status. On a work item page, **Findings** and **Flow metrics** are tabs.
On Backlog the stone leads the summary; on List and Search it sits right after the issue key.

Each finding explains why it applies to that work item. **Likely to be late** shows whether the
work item has used at least 70% of its delivery target or the median in the cycle time bar's likely
range exceeds the target. **Reopened after Done** shows the saved dates and how long the work
item stayed in Done. Scope changes name the sprint and when the work item was added or removed.
Project-wide patterns and closed-sprint stalls and carry-over appear in the analysis views.

Rules for one project, such as delivery targets, blocked periods, workflow and estimation, are set
in that project's **Settings** in One-Shot Analysis. **Blocked periods** counts time a work item
spends waiting: Flagged (Impediment) and Blocked by links always count, and you can select labels
that mean a work item is blocked.

Bulk Archive depends on Jira's archive API, an eligible Jira plan, and administrator permission.
Subtasks stay visible in its preview but Jira archives them through their parent issues.

## Use Epic Audit

Open Epic Audit in the side panel, choose a project or team, and select **Run audit**. Its findings
are saved in local IndexedDB and shared with enabled issue, Backlog Epic panel, and Timeline places.
Jira pages show saved results only and never check epics on their own. Select **Update** to check one
epic immediately. An epic Yeeha has not checked shows a grey **not checked yet** stone; its popover
offers **Check this epic** and **Open Epic Audit**. Epic popovers and the project glance show the
epic's two cycle-time clocks, from its own status and from its work items, against the target.
Yeeha uses Plans **Target start** and **Target end** when both give a valid range. Next it tries
the epic's Jira **Start date** and **Due date**. With only a due date, Yeeha takes the start from
the first work item that started, when known. Otherwise it uses the rolling epic target for the
project, which defaults to six weeks. In Insights, **Cycle time** shows which Jira dates or setting
supplied the target. If the Jira dates are wrong, correct them in Jira and update the check.
**Export CSV** includes the target start, end, and source.
The coverage note explains missing evidence and links to Project Health when broader Project Data is
needed. Existing settings under **Options → Jira page enhancements** control where Jira-page
findings appear.

## Use issue templates

For a short walkthrough with screenshots, see [Issue templates and snippets](issue-templates.md).

**Options → Jira page enhancements** has one entry per side panel feature. **Issue Templates**,
**Bulk Subtasks** and Epic Audit's health below the work item title are on by default. Epic Audit in
the Backlog and Timeline and **One-Shot Analysis** are off by default.
Each entry has one switch and a **Where it appears** list to turn single places off.

Under **One-Shot Analysis**, enable **Project Health findings** for the Backlog, board, list view and
search, or Timeline. A visible work item with findings in your current saved Project Health result
shows the Yeeha insights stone. Select it to see the findings; the info icon shows where they come
from and how recent they are, and the loupe opens the work item's details in Yeeha. Epic Audit
findings for the same row appear in the same saved finding list. The Insights tool on a work item
page shows the same findings, with flow metrics below.

If a task is Done while its sub-tasks are still open, the parent task's stone shows **Done with
work still open** and the saved finding names the open sub-tasks.

The badge shows new findings or findings that have become more severe. Open the stone to see
which rows are marked **New**. Opening marks them as read and hides the badge by default. To keep
badges until you act, turn off **Mark findings as read when opened** in **Options → Jira page
enhancements**. Then use **Mark as read** in the popover. **Mark as unread** brings the badge
back for every current finding. **Acknowledge** also mutes the stone to grey until a finding is new
again. The setting applies to open Jira tabs
and to Project Health work item details in the side panel. Epic Audit stones keep their badge
when saved Project Health findings are disabled or unavailable for that work item.

The template icon right of Jira's top-bar **Create** button, **Create from template**, starts a work item
from any of your templates on the site. Templates from the project you're in come first, and a search
box appears once you have nine or more. Jira opens **Create** in the template's project and work type
and fills it in. Turn the button off with **Beside Jira's Create button** under Issue Templates in Options. On an issue, **Insert snippet**
and **Templates** sit next to the title; in Jira's Create dialog, **Subtasks**, **Snippet**, and
**Template** sit in the header; in the backlog's inline **+ Create** row, **Template** sits
right after the work type, so you can pick it before typing the title.

1. **Save.** Choose **Save as new template** from **Templates** below a saved issue's title or from
   **More template actions** in the **Create** header. Name the template and tick the fields to
   include. Description starts ticked. Save Summary as a **Prefix** (such as `Kickoff: `) or as
   **Full text**. Sprint, versions, Epic Link, and date-time fields appear under **Not supported**
   because their values go stale. Due date and custom date pickers can be saved as relative dates.
   You can also save Components, custom select fields, Assignee, Team, single-line text, custom
   paragraphs, and Original estimate when Jira offers them for the issue type. Saving yourself as
   Assignee stores **Me (whoever uses the template)**. Enter Original estimate as a Jira duration,
   like `2h 30m`. **Parent** can be saved if
   it isn't done. Each time a template is used, Yeeha checks the parent still exists, isn't done, and
   can take that work type, and skips it with the reason otherwise.
2. **Apply.** Open Jira's **Create** dialog, choose the project and issue type, and choose **Template →
   Apply template**. Pick one by name; templates for other work types in the project are listed too,
   and choosing one switches the draft to that work type. Yeeha fills empty fields and Jira's
   untouched defaults, adds the Summary prefix, and appends Description and custom paragraphs.
   Single-line text and Original estimate fill only empty fields. Relative dates fill empty or
   untouched date fields using the Jira account's calendar day plus the saved number of days. The
   result lists what was filled, what kept your value, and any field you need to set by hand. If
   Jira no longer offers a saved option, Yeeha names the value it left
   out and can still apply the other allowed choices. Yeeha names the Assignee or Team and the
   reason if Jira rejects the value. If a field is hidden in Jira's compact view,
   switch to the full view in **View options** and apply again. Review the issue, then choose Jira's
   **Create**.
3. **Start from a template on an issue page.** Choose **Templates → New work item from template…**
   and pick one of your templates for that project. Jira opens **Create** with the chosen issue type
   and applies the template. Review the fields before you create the issue. The saved issue stays
   unchanged and unlinked. Finish or close any open Create draft first.
4. **Insert a snippet.** To save a reusable Description block, put it in a **Create** draft and
   choose **Save as template → Description snippet**, or **Snippet → Save Description as snippet…**
   to reuse the Description of a saved issue or a Create draft. Choose **Insert snippet** in the Create header
   or next to a saved issue's title, then pick a snippet for the current project and issue type. On a
   saved issue the editor opens if needed. Review the result and use Jira's **Save** or **Cancel**.
5. **Create many issues from the backlog or a board.** Choose **+ Create** in a sprint,
   the Backlog list, or a board column's create card, then **Template**, and pick a template. Jira switches the work type to match.
   Type a title and press Enter as usual; repeat for the next one. Each new issue keeps your title
   and gets the template's other fields, and a short "Applied to …" note confirms it. If a field
   can't be set, a message names the issue so you can fix it there. Choose **No template** or change
   the work type to stop. Clicking away keeps both your title and the template.
6. **Add subtasks.** When you save a template from an issue that has subtasks, tick **Subtasks**
   to keep their titles. You can also add, rename, or remove subtasks in the side-panel library.
   Every issue you create from that template, in the Create dialog or the backlog, gets those
   subtasks right after Jira creates it. A short note confirms how many were added, or lists any
   that couldn't be created.
7. **Manage.** Choose **Open library** from either menu to open the side-panel library. Templates and
   snippets for the issue open in your tab are listed first, under **For** and the issue key. There you can
   rename, copy, or export a template with the buttons on its row, choose Jira options, edit text
   and estimates, set **Days after use** for a relative date, or remove the stored team. For
   Assignee, choose Me, keep the stored person,
   or remove Assignee. You can also replace values from the
   issue open in the tab, copy a template to another project, or delete it. **Update existing template…**
   also works from an issue: tick the fields to take from the issue, and tick a
   field the issue has no value for to remove it. The **Result** column shows the template after
   saving. To change Description or a custom paragraph, choose **Edit in Jira** in the library.
   Jira's Create dialog opens with the template applied. Edit the field there, then choose
   **⋯ → Update “template name”**; it opens with your changes ticked.
8. **Back up and share.** **Export all** (or **Export** on one template) downloads a file. **Import…**
   adds templates from such a file to your account. Colleagues on the same Jira site can share
   templates this way; files from another Jira site can't be imported.

Templates are stored in this browser for each Jira site and account, and only the signed-in account
sees its own. Images and files in a template's Description stay linked to the issue they came from,
so people without access to that issue can't open them.

### Variables

Type a variable as plain text in Summary, Description, a custom text field, or a subtask summary.
Yeeha fills it in each time you use the template or snippet. Custom paragraph fields show Jira date
and mention nodes just like Description.

| Variable | Becomes |
| --- | --- |
| `{date}` | The day you use it. Description shows a Jira date. |
| `{date+7}` | 7 days later. Any number works, and {date-1} is the day before. |
| `{me}` | Whoever uses it. Description shows an @mention, other fields show the name. |

Date offsets support 0 to 3650 days in either direction. The day of use follows your Jira account's
time zone, with the browser time zone as a fallback. Tokens split by formatting or written in
code stay as typed. **Edit in Jira** opens the stored variables as typed. When saving from a draft
where values were filled in, the review shows the variables Yeeha kept and any that will be removed.

## Run Project Health

A project in One-Shot Analysis has five tabs: **Data** (the Project Data copied from Jira),
**Health** (Project Health), **Analyses** (sprint, release and custom analyses, chosen with the
switch at the top), **Forecast** and **Settings**. The arrow before the tabs goes back to all projects.

1. Open **One-Shot Analysis**, choose **Add a project**, pick the Jira project and choose
   **Add and load data**.
2. Yeeha opens the project's **Data** tab and starts loading. For a project you added before,
   choose **Load Project Data** there.
3. Resolve the estimation-field prompt if Jira's configuration is ambiguous.
4. Wait for Full initialization to finish. It acquires Project Health and recent completed sprints
   with valid start and completion intervals (`start < planned end` and `completion >= start`,
   including sprints closed early), then saves their observations. A closed sprint with missing or
   inconsistent dates remains visible as catalogue-only and does not stop the other analyses; a
   recent sprint whose issues are not yet loaded appears as **Not loaded** instead of zero and is
   excluded from median and average delivery pace.
5. Open **Health** (or one of the initialized recent sprints) to view the stored result.
   Use **Update analysis** when you want a new saved result.

Project Health uses a bounded project scope. It is not a live Jira dashboard. The result records
when it was calculated, when its current issue data was observed, and how far historical evidence
can be replayed safely.
If the 90-day overview reaches its import limit, open **Analysis details** and expand **Limits of this
analysis** to see mapped notes about limitations that affect a visible result. A note identifies
the measure, period, and recorded reason. A positive count appears only when saved for that exact
population and reason. Routine counting rules and unknown codes are omitted, and the notes control
is hidden when there is nothing to show.

During Full initialization, the Project Data status keeps the completed setup work visible while
showing the current Health or numbered sprint phase. If a membership check or analysis fails, the
status names that exact sprint/phase and previously committed Project Data remains visible for
local recovery.

## Find and import sprints

Open **Sprints** from a project to see the sprints saved in Project Data. The five featured active or
closed sprints appear under **Recent sprints** as compact cards. Each card shows its name with the
state as coloured text, the date range, and from the saved analysis the work item count, finished
count and velocity in points (or the next action when it has not been analyzed). Sprints still
marked active after their end date appear first, with **End date passed** beside the state and a
small refresh icon (**Refresh from Jira**) at the top right. Select anywhere on a card to open the
sprint.

Use **Search saved sprints** to find any sprint in Project Data by name or ID. Results are grouped as
Future, Active, Closed and Unknown. Selecting one opens its sprint page from saved data, even when
its work items have not been loaded.

Choose **Check Jira for new sprints** to check Jira for sprints not yet saved in Project Data.
A popover under the button shows the check and its result: the new sprints, or one line saying
there are none. Choose **Add and analyze** to load the sprint data and calculate
its analysis. A paused action can be resumed; another active Project Data action can temporarily
disable the button.

## Find releases

Open **Releases** from a project to see the five most recent releases saved in Project Data. Each
card shows its name with the state as coloured text, the date range, and the saved work item and
points numbers, or the Project Data state when it has not been analyzed. Select anywhere on a card
to open the release.

Use **Search saved releases** to find a release in the local catalogue by name or ID. Searching and
opening a release read saved data. Loading its work items and running its analysis are explicit
actions on the release page.

Choose **Check Jira for new releases** to check for releases not yet saved in Project Data. A
popover under the button shows the check and its result. Choose **Add and analyze** to load the release data and calculate its
analysis. A paused action can be resumed; another active Project Data action can temporarily disable
the button.

## Create a custom analysis or analyze a sprint/release

- Initialized recent completed sprints already have their receipt and observation; open them without
  **Load data** or **Analyze**. For another sprint whose exact evidence has not been acquired, choose
  **Load and analyze**; the same action resumes or reloads sprint data when required and creates the
  analysis after acquisition succeeds. Releases retain separate **Load data** and **Analyze release**
  actions.
- Full initialization and **Update** also load and analyze the active sprints. A
  sprint's **Load and analyze** remains available for a retry.
- A sprint still marked active after its end date shows **End date passed** on the Sprints list and
  a note on its page. **Refresh from Jira** reads the sprint's current state (usually closed), then
  updates its data and analysis and your current saved analyses. It is safe to repeat. **Update**
  does the same for every stored active sprint that Jira no longer lists as active.
- Open **Custom analyses**, choose **Create analysis**, enter a name, and use the column-header filters
  to find local members. Use the checkboxes or Add/Remove filtered actions to change the draft.
  The saved definition freezes those numeric Jira work item IDs and a member-derived start date;
  it does not make a Jira request or create a private cache.
- If a work item is not in local Project Data yet, choose **Add work items**
  in Project Data, or add it in the composer. Enter bounded current-project work item keys or a
  project-constrained JQL clause; the same project-owned acquisition adds the evidence to the
  shared pool. Search by key is for finding
  a stored row, not for changing membership identity. Expansion can be paused and later resumed; a
  failed or paused checkpoint freezes its saved scope for Retry/Resume, and closing/reopening the
  surface reconstructs that checkpoint instead of losing the work.
- Open the saved analysis and choose **Analyze**. This reads only its frozen membership generation,
  keeps unavailable members in the candidate/available counts, and makes no Jira request.
- Closed sprints and released releases change only when **Update analysis** is selected.

If an update fails, Yeeha keeps the previous successful result and shows the failed attempt.

Custom selectors are editing recipes over the local Project Data pool, not live Jira filters.
Only **Save analysis** changes the frozen membership generation; later Project Data growth or field
changes do not reapply the selector. They may be evidence-limited and do not represent every Jira
work item unless the acquired source contract proves that. **Retained Project Data** means a current-
project work item in the pool that is absent from the latest valid Project Health generation; it does
not mean old or low-quality. Project Health remains bounded by its own latest Project Data.

**Update** checks Jira for changes, then updates Project Health, the active sprints and your saved
analyses once. Jira's updated value and current evidence values prove when stored work item history
is unchanged. Reused records keep their history and move their observation clocks. Update searches
from the observation of a complete, uncapped changes receipt; when that receipt is unavailable, it
uses the Project Health observation, and it skips the search if neither observation exists. The
search uses a one-hour safety margin and loads the newest changes first. When more than 5,000 work
items changed, it loads the newest 5,000 and reports that older changes outside Project Health are
not loaded. A capped search uses the Health observation as the next anchor.
**Add work items** (by key or JQL) is the separate additive project-owned acquisition described above; a capped
JQL expansion keeps the newest work items. Both use the shared pool and neither changes a saved
custom membership automatically. A compact status row shows when the copy was last updated, next to **Update**. Update opens a
dialog with the steps, progress and result (how many work items changed in Jira, and how many Jira
requests the whole update made, including attempts that failed or were rate-limited); the update keeps running when you close it, and selecting the status row opens it
again. Open **Last load and maintenance** for scope receipts, **Download diagnostics** or
**Remove Project Data**. Removing Project Data lets you initialize the project from scratch. If the
composer selection changes while expansion is running, the returned work item IDs are merged into
the latest selection rather than overwriting that edit.

When Project Data, Project Health, Forecast, diagnostics, an epic, or a work item notes that local
data hit its import cap, has incomplete history, or is missing work items, select **Fetch missing
data** next to that note to load only the missing pieces from Jira in bounded batches (with **Pause**
and **Resume** for multi-page loads) and refresh affected analyses without removing saved items.
If older items remain past the batch cap, or Jira restricts or deletes requested work items, the
remaining note stays visible so you can see what is still missing or load another batch.

**Work items** at the bottom of **Data** lists every work item stored locally for the project. Use
**Add work items** in its heading to open or resume a Jira key or JQL expansion. Its scope switch
shows the total on **All**; the other choices narrow the list without repeating the count. If work
item classification is unavailable, the total appears beside the heading instead.
Search, sort, filter by any column, and pick columns with **Columns**. The table shows a match count
only while a column filter is active. A work item in Project Health opens the same view as in Flow
details, with its status timeline and cycle time; the others show their stored fields. The list only
reads; custom analyses choose their work items in their own editor.

## Read Project Health

Project Health answers two questions in plain sentences: how many finished work items (stories,
bugs, tasks) and epics stayed within the project's limits (14 and 42 days by default, set under
**Settings → How long should work take?**), and which open items to raise with the team.

On a Jira project page, open **Project Health summary** to see those verdicts and the last 90
days of cycle time for Task, Story, Bug and Epic, where the project has those types. Choose other
work types and their order under **Project Settings > Project Health > Popover work types**. Hover or
focus a row to see its sample size, median, target count and how time is measured. Four or more
finished work items also show P25, P75 and P85. Smaller samples show the median and count, and
empty rows say that nothing finished in the period. **Typical sprint pace** appears when at
least two recent completed sprints are loaded. It includes the median points when available.

- **Flow details** opens a compact summary of how long finished work items took, when that chart is
  available, plus the number of recent patterns worth discussing when present. Otherwise it says
  that charts and every work item are available and explains that duration appears after work items
  finish. Open it to see the charts, findings and every work item in the analysis.
- **Work items** gives a sentence such as "160 of 192 work items were finished within 14 days", a
  bar showing that share, and how many took longer. The goal is all of them. One line compares the
  most recent period with the one before. Select the period length to see the date ranges.
  **Trend period** changes the default 14-day length and the start-day setting aligns the periods. **N other finished
  items are not counted** lists finished items left out of the number and why, such as items
  imported with unreliable dates. Open and not-started items are not listed there.
- **Epics** follows the same pattern and shows how many open epics are past the limit based on
  the time since their work started. Expand **Epic delivery probability** to calculate a live
  estimate for each open epic, including To Do epics. A near-term Plans or Jira date gets a
  likelihood word up to **About even** when enough history is available. With a rolling target, a
  passed date, or a date farther out, the row can show when work would finish at its recorded pace.
  A passed explicit date also shows the overdue days. If all work is done, the sample has no
  finishes, or an estimate is unavailable, the row explains why. **Review these starts** opens
  the **Started when created** review. It flags work that started at creation or on a UTC day
  when at least 20 work items were both created and started. Confirm **Leave out** for Delivery
  targets if their starts are unreliable, then reopen the list to calculate again.
  **Show the data behind this** explains the replay, remaining work, weekly finishes, and target
  source. For a finish date, it shows the typical and cautious dates when available and whether
  the pace uses the epic's own weeks or its share of project finishes. The replay assumes the
  remaining work stays fixed. The same estimate appears in Insights.
- **Look at these now** lists overdue or at-risk work items, epics past their target, and epics
  with blocked work.
- **Tidy up in Jira** groups epics whose status disagrees with their work, work items whose status
  disagrees with their sub-tasks, epics with **No work for 90+ days**, and blocked work that has
  no flag. It also lists work items left untouched for a long time.
- **What tends to be late** appears only when estimates are recorded for most finished items.


Sprint reports are under **Analyses**. Each listed work item shows an icon for its type and opens
the work item details when selected. Each attention group starts with a question for the team.
**Open in Jira** opens the matching search when the full list is available.

Epic findings use saved work items that belonged to the epic at the analysis cutoff. Project Health
discloses limited findings when saved parent history leaves membership uncertain, a team filter
hides work items, or the child lookup is paused, fails, or hits its limit.
Findings that depend on every work item, such as **Started before any work**, and measures of time
across those work items are shown only when the full set is available.

**Work item and its sub-tasks disagree** also flags a To Do parent with sub-tasks already started,
an open parent whose sub-tasks are all Done, or an In Progress parent whose sub-tasks are all
still To Do. The checks that depend on every sub-task need complete saved data. With incomplete
data, an open sub-task count starts with "at least". The disagreement groups list one link per
proven affected child, with saved type and status when known, and show partial coverage once per
group. In the Jira project glance, these findings count on the parent's work type chip.

**Waiting longer than usual** appears in Project Health and Jira Insights when an open work item
has waited longer than usual for review or test. It applies with or without sub-tasks. Moves
between two waiting statuses count as one wait. The usual wait comes from at least five work items
that finished in the last 90 days and had a proven wait. If the history cannot establish the wait, the
evidence explains why. Work items left out of Flow are also left out of this check.

Under **Settings**, **Waiting for review or test** shows the current selection. **Suggested**
identifies the workflow-based choices until you save your selection.

**Time per status** in Flow details shows median time in each In Progress status for finished work
items in the saved analysis. **Waiting share** shows the percentage of those work items' total
cycle time spent in the waiting statuses, with the sample size and median wait. This works in Project
Health, sprint, release and custom analyses. Work items left out of Flow are also left out here.
The result names any suggested statuses it used. To choose your own, open **Waiting for review or
test** in **Settings** and save your choices. Missing history is explained, and a proven zero is
shown as zero.

**Opening an epic** shows how long it has been running against the epic limit, how many of its work
items are done, the open work items that keep it open (longest running first, then those not
started), the done work items behind a disclosure, a timeline of its work items, and the clocks
the saved data supports. It shows the stored epic findings and says when the epic has no parent
linked. Select a work item to open it. In the dialog, **Back to** returns to the epic.
The issue view, Backlog Epic panel, and Timeline Insights popovers also show the live delivery
estimate above saved findings. They use the same evidence and withheld reasons as the Project Health
list. If Jira reports **Update required**, reload Yeeha before reading the estimate.

## Use the Epics tab

Open **Epics** between **Health** and **Analyses** in your project or team workspace. The views
use saved Project Data and Project Health.

- **Planning** lists epics dated for the upcoming period, or open epics that have yet to start
  when no dates match. It compares work item counts with past epics when there is enough history.
- **Review** shows how long each epic took or has been running, how many work items it finished,
  and how much work joined after it started.
- **Report** summarizes the same period for stakeholders, with delivery figures, an epic table,
  planned work for the upcoming period, and notes on the saved evidence.

Set a first start date, length and optional cooldown under **Settings → Delivery targets → Cycles**
to use numbered calendar cycles. Review and Report share the period and let you step through ended
cycles. Without those settings they show the last six weeks, and Planning shows the next six weeks.

## Read an analysis detail page

Project Health, sprint, release, and custom pages show the analysis name once at the top. The
controls underneath keep routine maintenance quiet while showing a recovery action when a result is
stale, unavailable, or not yet created. Open the **Analysis actions** menu to update, clear, or
delete an analysis. In development builds, it also offers **Download diagnostics**, **Include work
item keys**, and **Download chart data**. Open **Analysis details** for calculation and data dates,
coverage, technical versions, diagnostics, evidence limits, selection context, and last-attempt notes.

Sprint and release pages show a load/resume/reload message only when their data is not complete. A
saved result remains inspectable while data is incomplete or loading. The result section starts with
**Results** and the selected/available issue count. Project Health shows an info icon beside **Work
item throughput** when subtasks are in scope and beside **Epic throughput** when epics are in scope.
Unknown work item kinds appear in an info alert at the top of the overview with a link to Project
Settings. No-result recovery stays available, and stale or malformed warnings remain beside the
result.
Sprint and release keep their collapsed capability-local disclosure, while custom analysis keeps
its evidence notes inside **Analysis details**. On Sprint pages, results read top-to-bottom as sprint
dates and freshness, **Outlook** (active sprints only; closed sprints omit it; active sprints whose end date
has passed show `No estimate: the sprint's end date has passed.` beside the top **Refresh from Jira**
notice), **Planned vs delivered** (a stacked bar above the counts), findings (including a
day-by-day summary and `Batch change:` labels under scope-change findings), key metrics, and charts.
With complete sprint history, the scope section shows the percentage of the original plan that
finished. **Delivered overall** includes points when available, for example **3 · 7 points from 2
estimated**. When scope counts are unavailable, the saved delivery total and any available points
appear on one line under **Delivered**. If the totals differ, a line counts the work items that
finished while still in the sprint at its end, which is why it can differ from **Delivered overall**.
The info icon on **Delivered overall** (or beside that line) explains what limits the totals. Charts show
their period in the chart context, and a colored Info trigger appears only when partial or
unavailable evidence has a useful explanation.

## Understand a result

Results may contain metrics, findings, issue drilldowns, charts, and limitations.
Limitations are deliberate: they tell you when Jira evidence was incomplete or the acquired
population was bounded. Project Health's overview explains how selected Subtasks, Epics, and
Unknown work item kinds are treated. **Analysis details** keeps the supporting evidence and
calculation context in the page.
**Limits of this analysis** shows mapped notes only when a limitation changes how to read a visible
result. Notes use the affected measure, period, and recorded reason. A positive count appears only
when saved for that exact population and reason; routine counting rules and unknown codes are
omitted, and empty note controls are hidden. Small-sample and other output-specific limits are
explained from the affected chart's Info popover or beside the affected metric. The affected output
carries its own unavailable or partial status. Yeeha does not display missing evidence as a healthy
zero.

Finding text shows its heading, counts, and evidence. The finding info popover explains what the
check measures and why it matters without repeating that visible information. Metric info popovers
keep eligibility, missing-data, or interpretation details without repeating visible titles, values,
or sample sentences.

An older result was calculated with older Project Data, settings, or analysis code. The page keeps it
inspectable but asks you to update it before treating it as the current answer.

### How work item kinds shape a result

Yeeha automatically maps Jira hierarchy level `1` to Epic, `0` to Story-level, and `-1` to Subtask.
The mapping does not depend on the issue-type name. If Jira does not provide a hierarchy level,
Yeeha falls back to Jira's subtask fact and the names Epic, Story, Task, and Bug; anything else is
Unknown. In **Project Settings**, assign any discovered type to Epic, Story-level, or Subtask, or
choose **Automatic** to return to discovery. The assignment is local and refreshes analyses without
another Jira request.

Every analysis automatically contains **Delivery flow** and **Epic progress** when their evidence is
applicable. Delivery flow uses story-level issues and selected subtasks attached to selected story
parents. Epic progress may show stored Project Data children outside the saved membership and labels
those counts **Outside Analysis scope**. Unknown and detached selected issues stay visible in Included
Issues but are excluded from calculations with a plain-language limitation. A failed capability does
not hide the other capability.

Custom analyses also have a collapsed **Related sprints** disclosure. It is intentionally compact:
it lists catalogue sprints connected to selected issues, selected counts, contributing kinds, and a
partial-membership note. Active or closed rows open the existing sprint Analysis. It never adds sprint
issues and has no local filtering.

### Read included work items

Stored Project Health, custom, sprint, and release results show one **Included work items** table
below the aggregate result. Its rows come from the saved observation, not a new Jira request. The
table uses the observation's analytical window and population: the 90-day overview for Project
Health, the frozen member generation and member-defined start date for custom analyses, primary
rows for current sprint/release, and proven participant rows for closed sprint/released release.
Only the current stored-result shape is supported. If the local result is malformed or unavailable,
the page shows the existing recovery/update state; it does not reinterpret a predecessor result.
Results from an older build require an explicit update and are not migrated.

Search matches issue keys and summaries. Parent/subtask rows stay together, orphan subtasks remain
visible in their own group, and paging shows 20 root groups at a time. The timeline has one shared
brush, status/blockage/scope tooltips, and keyboard-accessible issue opening through the existing
local dialog. At narrow widths, the Included work items title and membership sentence take a full
row, with Collapse all, Expand all, and Reset timeline in a wrapping action group below. Each recent
sprint detail offers **Open sprint analysis** to the existing sprint page.

The Included work items table is local-only: browsing, searching, paging, zooming, opening a work
item, and following an already-prepared sprint link do not acquire Jira data. Missing display
metadata is shown with fallback text; a corrupt or incomplete published generation leaves the
aggregate result visible and asks you to use **Update analysis**. The table does not add a retry
command, raw-history replay, exports, or the retired V4 issue-card grid.

Opening an issue shows its stored detail view. It includes status and estimate context, Cycle times
and Blockage metrics, an inspectable status rail, the stored timeline, and any source limitations.
Completed issues show cycle time from configured cycle start to completion; ongoing issues show
cycle age through the analysis cutoff. Lead time from creation to completion appears second.
These values cover the issue's whole history, also work done before the analysis window: an item
started before the window shows its real cycle time, and work closed, reopened and finished again is
dated by its last completion. The timeline still shows only the analysis window. If the saved
history does not reach back to the issue's creation, its values are marked as limited.
The same metric/timeline presentation appears in the optional Jira issue widget, whose explicit
Retry/Refresh action remains the only way it acquires current issue evidence. Opening or inspecting
the stored detail view does not contact Jira.

Each metric's inspect explanation shows only the timestamps and inputs used for that metric. Done
issues call the first value Cycle time; ongoing issues call it Cycle age, while Lead time remains
second. Explanations use plain language and exact local timestamps including seconds and timezone.
Older saved analyses may say that a fact was not recorded rather than guessing from the Analysis
window. Metric values and calculations are unchanged.

### Change Project Settings

Open **Settings** in your project. The sections cover delivery limits and trends, blocked time,
which Done statuses count as deliveries, and which work items to leave out. Open **Jira fields
and work types** to choose an estimation field or how Yeeha treats each Jira work type. Work types
without a specific estimation field use the project choice. Changing that choice first prepares
stored Project Data locally and requests missing evidence from Jira when needed.

Use **Waiting for review or test** to select the project's In Progress statuses where a work item
is expected to wait after all its sub-tasks are Done. Yeeha suggests statuses such as **Review**
and **Testing** until you save a choice. Saving a change marks the analysis out of date.

Timeline statuses use automatic shades of their category colour in work item timelines and the Jira
widget. There is no per-project colour setting.

Select **Save changes** in the sticky bar to apply the draft, or **Discard** to return to the saved
values. Team workspaces use **Save team** separately to validate their name and source in Jira.

### Use Delivery Forecast

Open a current sprint or a custom analysis to estimate how many unfinished items could be
finished by a date.

On an **active sprint** page with a known board (one associated board in the catalogue or a board
previously chosen on **Forecast**), OSA calculates the sprint likelihood automatically and shows a
range bar under the summary:

> In 37 of 64 combinations of recent weeks, all 12 unfinished items finish by 28 Nov.
> Typical: 10 · Cautious: 8 of 12.
> Based on Board Platform Board, 1 Sept – 27 Oct 2026. Assumes similar work and people as in those weeks.

Select **Plan a different scope or date** to adjust the item count, date, or pace on the
**Forecast** page. When zero or multiple boards are associated and none is saved yet, the sprint
page links to **Choose a board on the Forecast page to see the likelihood**.

On the **Forecast** page, use **What** to pick an active sprint, unreleased release, saved custom
analysis, or **Enter a number** without contacting Jira. The **Work items** | **Points** switch is
always shown; **Points** needs an estimate on at least 80% of finished items in the history window
and is otherwise disabled with the reason. **Team capacity** uses expected headcount and team-wide days off to adjust the
planner estimate.

On **custom analyses**, OSA automatically checks your saved project history and calculates an
estimate right away. To inspect a different target date, enter **Target date** and select
**Calculate estimate**. Above the estimate, up to three short status lines flag automatic history
checks:

- **Enough history** — green when 8 full recorded weeks and zero omitted items apply, or amber when
  fewer than 8 weeks or omitted items exist.
- **Stable pace** — compares the median of the last 4 recorded weeks against the earlier weeks when
  at least 6 recorded weeks are available.
- **Excluded work** — shown only when excluded items or non-delivery statuses leave items out, with
  a link to inspect excluded rows.

The estimate is summarized in one sentence, followed by a proportional range bar and a full-scope
line:

> By 14 Sep 2026 you'll likely finish 1–2 of 3 items.
> Finishing all 3: in 16 of 64 combinations of recorded weeks.
> At the recorded pace that needs about 1 week (typical) to 3 weeks (cautious).

When cautious and typical counts are equal, it says `about 2 of 3 items` (or `all 3 items` when both
equal the target). If finishing all items needs more than 8 weeks, it says `more than 8 weeks`.

Open **Show the data behind this** to see the reference history window, when recorded history ends,
the combination method explanation, the **Possible outcomes from saved history** distribution chart
(grouped bars are display buckets only; full-scope counts read the exact final histogram bin),
included/omitted history rows, Done items missing completion transitions, and any non-delivery status
exclusions. Opening the disclosure does not calculate a new estimate.

The estimate uses four to eight weeks of saved project history, combining the number of items
finished in each recorded week in every possible way (one recorded week per week of the plan). Items
closed as Canceled, Won't Do, Duplicate, and similar are not counted as delivered; you can change
them under **What counts as delivered?** in Project Settings.

Only items classified as Stories in Project Settings count. This can include other Jira types,
such as Tasks or Bugs, depending on your settings. Epics, subtasks, completed items, and items
excluded from Forecast do not count toward the unfinished total. Estimates and start dates are
not required. If the selected items or their current statuses cannot be confirmed, Forecast shows
what is missing instead of silently leaving those items out.

**Data through** inside **Show the data behind this** is the last date covered by the saved data,
not today's date. You can choose a target date from today through 56 days later and select
**Calculate estimate** to update the horizon.

Open **Show the data behind this** to see:

- reference history scope, recorded-history end, and the combination method explanation;
- the **Possible outcomes from saved history** distribution;
- which selected items count;
- how many items finished in each week, including weeks with no completions;
- which history could be used and which items were left out because details were missing;
- items marked Done whose completion date is missing.

Any gap between saved history end and today is unknown; OSA does not invent deliveries during that
time. For selected Jira items, OSA assumes that the saved unfinished work is still unfinished.
Refresh Project Data to use newer observations.

Missing history is not treated as no work. If every usable week has no recorded completions, both
count facts are zero and work could still finish. If there are fewer than four weeks of usable status
history, no estimate is shown. Refresh or add more Project Data, or check which items you excluded
in Forecast settings. These actions do not guarantee that enough history will become available.

For part of a week, the estimate spreads the weekly count evenly across days. It does not adjust
for weekends or holidays. Opening the explanation does not calculate a new estimate.

Project Health, closed sprints, and releases do not show a completion estimate.

### Use the project Forecast page

Open the project **Forecast** tab (`What can we finish, and when?`) to see an answer right away:

1. The page picks the first offered sprint for the selected board when you open **Sprint** without
   a sprint selected. For a what-if, the starting scope uses the active sprint ending soonest,
   the nearest unreleased version, or 20 work items.
2. Pick **Sprint**, **By a date** for a likely count by a deadline, or **When done** for a likely
   finish date. Press Tab to reach the question switch and use the arrow keys to choose. An
   explicit what-if question stays selected when sprint data finishes loading.
3. Choose a release or saved analysis under **Forecast for** to use its current unfinished count,
   or edit **Work items** to plan with your own count. **Pick a date** opens the calendar or reveals
   a date field if the calendar is unavailable. **Adjust for absences** lets you enter people
   available and workdays the whole team is off. If every workday through the target date is off,
   the forecast shows zero completions by that date.
4. **Data quality** explains the rating and **What limits it** lists the Jira habits and any sprint
   limits. Tick the work items you want to leave out and confirm **Leave N work items out of
   Forecast**. Weekly history can also show how leaving them out affects the counted finishes. **Left out of Forecast** lets
   you restore them, even when data quality cannot be rated.
5. Use the **Work items** | **Points** switch to choose the unit for **By a date** or **When done**.
   **Points** needs estimates on at least 8 in 10 finished work items in the forecast history. If
   **Points** is disabled, the caption shows the recorded coverage when available. Missing estimates
   affect the data quality rating when the forecast uses points.

The estimate is transient. Yeeha remembers the usual team size for this workspace in the browser.
Clear the field to remove that saved number. Leaving or reloading the page resets what-if
availability and days off.

### Forecast sprints on the Backlog

Turn on **Sprint forecast** under One-Shot Analysis in **Options → Jira page enhancements**. Each
active and future sprint header on the Backlog then shows a small count bar. Open it to see one
answer:

- For the running sprint: how many work items are done, closed without being done, or still open.
  The answer says how many of the open items could finish by the sprint's end date. The bar caption
  also tells you how many could stay open.
- For a planned sprint: how many work items are planned, and how many of its planned work the team
  finished in the sprints compared.

The range comes from the board's last three to six finished sprints with usable history, measured
at the same point of each sprint and against its scheduled end date. For a running sprint, the
reason tells you what share of later finishes in the sprints compared were work added later.
For a planned sprint, it gives the range of planned items the team finished in those sprints.
When there is not enough history, the popover says why in one sentence and
offers the next step, for example **Load 3 past sprints** or **Fetch this sprint**. Overlapping
active sprints on the same board show progress only because they share that board's history.
Active sprints on different boards can each get a forecast. If the forecast would need to cover
more than 8 weeks, the answer says "This sprint runs longer than 8 weeks, too long to forecast."

**Added from** in the project Settings decides when work counts as added rather than planned: at
the sprint start, from the next day (default) or after two days.

The popover shows at most one sprint habit that matters now, for example that the end date has
passed, and links to the side-panel Forecast page with **Open in Forecast**.

The side-panel **Forecast** page opens on **Sprint** with the active sprint and offers the next two
planned sprints of the selected board (plus a sprint you opened from the Backlog). It shows the same
answer and an info popover with the sprint dates. **Sprints compared** lists each planned end date,
the date it actually closed if different, and how many items finished by the earlier of the two. It
also says how many sprints were left out of the comparison and why. **Sprint habits** shows each fact, one suggestion, and any
earlier counts, for example "Earlier: 13 Nov 3 of 52 · 15 Oct 8 of 61". Late planning counts items
added after the sprint started out of the planned items. For a running sprint enter **Individual
days off remaining** and **Whole-team days off remaining**. Days entered earlier are applied only after you confirm how
many are still ahead. Work items that have been in progress unusually long are listed with their
keys so you can review them or leave them out. A saved sprint analysis shows the answer as of its
calculation, with its saved habit in **Sprint habits**. In Project Health, the most recent observation
becomes the dated fact and older observations are listed below it.

### Coverage and eligibility

**Items and completion history** is available in the **Analysis details** disclosure. It shows how
much of the analysis is finished and how much is still open; it does not predict what will finish
next. **Current work** and **Past sprint** describe whether the rows come from ongoing work or a
completed sprint. The disclosure also calls out exclusions, missing timing, and unavailable status
when present.
If no coverage is available, it says **No completion-history summary is available.**
Releases remain descriptive and do not show forecast coverage.

Chart-bearing analysis results show a calendar icon in the top-right of each chart header,
immediately before the availability info icon. Select it to see an explanation of the stored
analysis period. It is not an interactive date-range control and does not change the chart.

### Review work items to leave out

In Project Health, select **Review work items** under **Work items to review**. In Project Settings,
use **What should be left out?**. Unusual dates can reflect bulk imports, quick status changes, or
long idle gaps. In **Suggested to leave out**, click a row to tick it. For longer lists,
**Showing X of Y** tells you how many rows are visible, and **Select all** includes the full
signal when available. Use **Clear** to start over. Choose Delivery targets, Flow, Forecast, or a
combination, then check the preview and confirm **Leave N work items out of calculations**. In
Settings, you can add an optional reason.

**Left out of calculations** lists the excluded work items and the calculations they are left out
of. Use **Restore** to bring a work item back into all its listed calculations. If you already
know the numeric Jira ID, open **Leave out a work item by Jira ID** in Settings. Enter the ID,
choose the calculations, and stage the exclusion. Entering an ID that is already listed replaces
its reason and calculation choices.

Changes in Project Settings are marked **Unsaved** until **Save changes** applies them. Project
Health and Forecast apply changes when you confirm and show a toast. The Forecast page and
planning guide leave work items out of Forecast and restore them to Forecast. These choices
affect Yeeha calculations and leave the work items and their history in Jira and Project Data.

When Forecast cannot produce count guidance, its target/history counts and bounded omission reason
remain visible. **Review Forecast settings** opens the same Settings editor for possible imported
history or target work items.

## Diagnostics and chart data

Open **Last load and maintenance** on Project Data and choose **Download diagnostics** to save
local diagnostic JSON. In development builds, analysis pages also offer a diagnostic download.
These support artifacts contain bounded operational and coverage facts, not Jira field values or
issue identity.

In development builds, analysis pages can download full chart data. Issue IDs and keys are omitted
unless you explicitly select **Include work item keys**. Treat an identified chart download as
private Jira data. **Download diagnostics**, **Include work item keys**, and **Download chart data**
are development-build-only Analysis actions.

## Privacy and storage

Open **Yeeha settings → Privacy** to see what your installed version reads, stores, and sends.
Yeeha adds tools to Jira Cloud pages on `*.atlassian.net` and uses your existing Jira sign-in.
There is no API token, Yeeha account, Yeeha server, analytics, or telemetry. The optional GitHub
release check asks for public `vanprime/yeeha` releases without sending cookies or Jira data. Yeeha
adds no account or device IDs or installed version. GitHub receives ordinary connection information
such as your IP address and browser headers.

One-Shot Analysis and Epic Audit keep saved project data separately for each Jira Cloud site and
account. Yeeha checks for expired project data in IndexedDB when the browser starts, on install or
update, and when you change the retention setting. The default is 90 days since the last confirmed
visit to One-Shot Analysis in the side panel. You can set it to 7–365 days in **Browser storage**.
Use **Clear data…** there to delete saved projects and analyses or templates, or to reset
notification read status, across sites and accounts. Removing Yeeha deletes its extension storage.

| Local storage | Purpose |
| --- | --- |
| IndexedDB `yeeha-v5` | Jira work item fields such as keys, summaries, statuses, dates, estimates, and link types. Also stores selected field history, project settings and adjustments, analyses, Epic Audit findings, read marks, local diagnostic records, and last-visit times. |
| `chrome.storage.local` | Preferences and UI state, notification read status, templates and Description snippets, forecast capacity, remembered project choices, and the last Epic Audit run per site and account |
| `chrome.storage.session` | The background worker’s recent Jira account check (site, account ID, and expiry). Reusing the check for a saved-data read renews it for 10 minutes. Chrome clears it when the browser closes. |
| `localStorage` | Theme, text size, and whether the template variables help is open |

The last Epic Audit run records when it ran, your choices (teams, finished-since date, and any epic
keys you entered), the project IDs and keys, and the keys of up to 2,000 epics the audit found. The
retention setting for IndexedDB project data does not expire it. **Clear data… → Projects and
analyses** removes it.

Project analysis pseudonymises assignees with an unsalted hash of their Jira account ID. It keeps
no assignee names or email addresses and saves no Jira comment bodies. Yeeha stores the signed-in
account ID in plain text to keep each site and account’s data separate. Saved templates can include
an assignee’s display name and account ID, along with text you save. Work item summaries and saved
template text can contain personal details. Epic Audit CSVs, project diagnostics, and template
exports are local downloads. Yeeha never uploads them.

## Network access

| Destination | Methods | Purpose |
| --- | --- | --- |
| Your Jira site | `GET`, `POST`, `PUT` | Read Jira data, create bulk sub-tasks and template subtasks, archive reviewed issue scopes, and read Issue Templates' fields and the signed-in account |
| `api.github.com` | `GET` | Check for releases automatically only when enabled, or manually via **Version info → Check for updates** |

## Recovery

- Resume an interrupted Project Data or scope acquisition when the page offers **Resume**.
- In the Project Hub, **Update all** updates every saved analysis in one run and shows
  "Updating saved analyses: N of M". If you leave the page, use **Continue updating N analyses**
  in the hub banner to resume the same batch.
- Use **Update analysis** to replace an old or malformed analysis body.
- Use **Remove Project Data** only when the project must be initialized from scratch.
- **Yeeha settings → Browser storage → Clear data…** can delete projects and analyses (only
  `yeeha-v5`), Issue Templates, or notification status.
- If a project's settings show **Update required**, choose **Reset to current defaults** in its
  Settings.
