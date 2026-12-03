# Engineering — openai/codex — 2026-11

Team metrics and risk. **No individual data appears on this page**, by design: individual profiles exist only on each engineer's own page and their manager's 1:1 agenda.

## Delivery

| Metric | Value | Basis |
|---|---|---|
| deployment frequency | insufficient evidence | insufficient evidence — needs a deploy feed (DEPLOYS_PATH) or GitHub Deployments; merges are not deploys |
| lead time for changes | insufficient evidence | insufficient evidence — needs at least one merged PR in the month |
| change failure rate | insufficient evidence | insufficient evidence — needs an incident feed (INCIDENTS_PATH); revert rate is a weak proxy |
| time to restore | insufficient evidence | insufficient evidence — needs an incident feed (INCIDENTS_PATH) with resolved_at |

## Flow

| Metric | Value | Basis |
|---|---|---|
| review latency | insufficient evidence | insufficient evidence — needs a review by someone other than the author — none of the 2 PRs inspected had one |
| work in progress | 1 PRs | median concurrently-open PRs (proxy: no board feed configured) |
| carryover | insufficient evidence | insufficient evidence — needs merged PRs in the month |

## Volume

- 0 PRs merged by 1 contributors
- Substantive share: 0 of 0 merged PRs

## Risk

- **deployment frequency** cannot be measured — needs a deploy feed (DEPLOYS_PATH) or GitHub Deployments; merges are not deploys.
- **lead time for changes** cannot be measured — needs at least one merged PR in the month.
- **change failure rate** cannot be measured — needs an incident feed (INCIDENTS_PATH); revert rate is a weak proxy.
- **time to restore** cannot be measured — needs an incident feed (INCIDENTS_PATH) with resolved_at.
- **review latency** cannot be measured — needs a review by someone other than the author — none of the 2 PRs inspected had one.
- **carryover** cannot be measured — needs merged PRs in the month.

## What we can and cannot measure

| Source | Availability | Detail |
|---|---|---|
| pull_requests | ok | 2943 pull requests in window |
| reviews | ok | reviews read for 2 of 2 PRs |
| board | unconfigured | no path configured |
| deploys | empty | repo publishes no GitHub Deployments in window |
| incidents | unconfigured | no path configured |
