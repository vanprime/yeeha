# Yeeha

Yeeha is a browser extension that extends Jira without paid plugins or external services. It runs against your existing Jira session and keeps product data in local browser storage.

## Installation

1. Download the latest release.
2. Open `chrome://extensions/` and enable Developer mode.
3. Click "Load unpacked" and select the release folder.
4. Pin the extension and open the side panel.

## Data Privacy

No API tokens or credentials are required. The extension uses your existing Jira session cookies with `credentials: "include"`, and has zero telemetry or tracking.

### Network Calls

The extension communicates only with:

| Destination | Methods | What for |
| --- | --- | --- |
| Your Jira instance | `GET` | Read issues, comments, links, projects, workflows, boards, and SCM metadata |
| `api.github.com` | `GET` | Check for extension releases |

### Local Storage

| Mechanism | What it stores |
| --- | --- |
| IndexedDB `yeeha-v4-osa` | Canonical current Project Health, audit/observation history, workflow profiles, and issue adjustments |
| IndexedDB `yeeha-v4-jira-issue-storage` | Current Jira source-domain records, per-project evidence revisions, and source-target mapping ledger entries |
| `chrome.storage.local` | Extension state, project metadata, content-script settings, and OSA settings |
| `localStorage` | UI preferences only |

## Project Health

Project Health is one canonical, locally stored analysis generation shared by the Jira project
widget, OSA Project Hub, Home, and Audit Project. An explicit refresh updates the fixed project
scope and any active supporting cohorts together. Supporting-cohort failures are shown separately
and do not replace a successful canonical project result.

If shared Jira evidence or calculation settings change, the previous generation is labelled
expired and current metrics stay hidden until Project Health is refreshed. Saved sprint/custom runs
remain timestamped history and never change current Project Health; estimate totals shown from those
runs are labelled `Saved-run estimate sum`.

Project Audits shows canonical Project Health observations and the current generation separately
from `Saved sprint/custom audits`; a zero saved-audit count does not mean Project Health has never
run. Home shows current selected/analyzed, parent/subtask, WIP, and done facts before trend
statements, with low-sample and coverage caveats grouped under Limitations.

In Project Hub, each represented sprint or release opens its exact captured delivery-slice view.
That view shows its captured window, membership, aggregate metrics, evidence limits, findings,
signals, and source-backed issue rows. Slices can overlap, so their totals are never added to make a
project total. Opening a slice does not refresh Jira or create saved audit history.

The compact Jira Project Health widget includes `Open full Project Health` when a generation is
ready. It opens that exact captured generation in the extension panel; if the browser uses a panel
or tab fallback, the compact summary remains visible. Expired or unavailable widget states keep
their Run/Refresh Project Health recovery action and do not link to a stale generation.

In Run Audit, the Project Health mode generates or refreshes the current canonical generation and
its canonical observation. It does not create saved audit history. The Saved Audit mode creates
immutable sprint, JQL, or dropped-issue history only after its explicit scoped execution.

On a Jira issue page, the OSA issue widget reads current issue evidence from the shared Jira store.
When the issue belongs to a ready Project Health generation and has complete eligible cycle-time
evidence, `Project Health context` compares it with that generation's project baseline and any
represented sprint/release slices. This comparison is cache-only and unavailable when Project
Health is expired, the issue is outside the bounded membership, or the evidence is insufficient.

## Sprint Audit discovery

Sprint Audit normally lists active and closed sprints from an accessible Jira Scrum board. Project
access does not guarantee Jira Agile board access. If no usable board is available, represented
sprints from current Project Health evidence appear under `From Project Health evidence` with their
capture time and cached issue count. Choosing one triggers a new Jira search constrained by both
project and sprint before audit; cached issue keys are never treated as current membership. If that
live search fails, the cached descriptor stays visible so it can be retried.

When a captured delivery slice has a numeric Jira sprint ID, its `Run current sprint audit` action
opens Run Audit with the project, sprint, snapshot, capture time, and captured count labelled as
provenance. It still requires `Load Issues` to fetch current Jira membership with the same
project-and-sprint constraint before `Run Audit` can create one normal immutable saved run.
