# WEBSITE_CONTENT_TRACKER.md — routekatha-app.github.io

Purpose: this repo's four legal/policy pages (privacy-policy.html,
terms-of-use.html, account-deletion.html, ugc-policy.html) contain
forward-looking claims and process commitments tied to the current
state of the RouteKatha app and its operational maturity. This file
tracks every such claim so none of them silently go stale as the app
and its processes evolve. Update this file whenever a tracked claim's
underlying reality changes, and update the corresponding page in the
same session.

**Maintenance rule:** whenever any of the four legal pages is edited
for any reason, (1) re-check whether that page's "Last updated" date
should bump, and (2) re-scan this tracker for any row the edit may
have touched or resolved.

---

## A — Forward-looking claims (update when the underlying feature ships)

| # | Page / Section | Current claim (as of July 2026) | Trigger to update |
|---|---|---|---|
| 1 | ugc-policy.html — Section 5 (How to Report Content) | In-app Report button described as "being rolled out as part of a future App update"; email is the primary reporting channel until then | Item 3 (UGC moderation MVP) ships the in-app Report button. Update Section 5 to describe the in-app flow as primary, keep email as a fallback. |
| 2 | terms-of-use.html — Section 8 (Free and Pro Tiers) | Pro tier is UI-present but marked "Coming Soon"; not purchasable; no payment currently collected | RevenueCat integration lands (Decision 146) and Pro tier actually becomes purchasable. Update Section 8 to describe real pricing/purchase flow, remove "Coming Soon" language. |
| 3 | account-deletion.html — Section 4 (What May Be Retained) AND privacy-policy.html — Section 7 (Data Retention) | Only legal-compliance records retained on account deletion; anonymised community-feed retention bullet was removed Chat 101 because handleUserDeletion actually cascades deletion of AggregatedRoutes and PublicMaintenance mirrors | Anonymisation-on-deletion feature (backlogged post-v1 as of Chat 101 — mirror docs stripped of user_id/alias and retained instead of deleted) is designed, built, and shipped. Add the anonymised-retention bullet back to BOTH pages, worded to match the new actual behavior exactly. |

## B — Process commitments (re-verify as real usage and tooling grow)

| # | Page / Section | Commitment (as of July 2026) | Re-verify when |
|---|---|---|---|
| 1 | ugc-policy.html — Section 6 (Our Moderation Process) | Acknowledge reports within 3 working days, take action within 7 working days, "where feasible" | Item 3's admin-app review pathway ships and real report volume exists. Confirm the SLA is actually achievable with real tooling and Abhijeet's solo-founder bandwidth; tighten or loosen the stated numbers to match reality. |

---

## Change log

- **2026-07 (Chat 101):** Tracker created. Account-deletion.html and ugc-policy.html
  shipped. Privacy-policy.html Section 7 anonymised-retention claim removed to
  match actual handleUserDeletion behavior (logged as row A3 above).
  Terms-of-use.html Section 8 updated for Pro-tier "Coming Soon" consistency
  with Entry 303's in-app decision, and Last updated bumped to July 2026.
- **2026-12-02 (PL Chat 23, decisions_v2 Entry 613):** privacy-policy.html Section 6
  "Right to withdraw consent" and account-deletion.html "stop syncing" paragraph:
  private backup now stays until "Erase my cloud backup" or account deletion, and
  turning consent back on backs up everything saved while it was off, privately.
  account-deletion.html now names Settings > Privacy > Cloud backup & community
  (there is no "Data Backup" section). Both pages' Last updated bumped to
  2 December 2026. Rows A1-A3 and B untouched. Publish with REL-4 (Rule 50).
