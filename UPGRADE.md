# Upgrade path: career-coach  (INTERNAL, not shipped in the .skill; currently DISABLED)

**Status:** the free edition shows no upgrade link. Enable it only if marketplace demand warrants: see `../upgrade-kit/README.md`.

**Free edition (this folder):** resume vs one JD, scorecard, top 5 fixes.
**Full edition adds:** tailored resume file, red flags, interview, pay, search, apply, GCP pack.

## Where the free edition sends users
`https://oculix.io/skills/career-coach?utm_source=skill&utm_medium=lite&utm_campaign=career-coach`: once enabled, shown once per session by `SKILL.md`. The link carries only the skill name; no user data.

**Status: this page does not exist yet.** The URL pattern comes from the owner; its existence was not verified. The link goes into `SKILL.md` only when `upgrade-kit/tools/upgrade.py enable` runs.

## Page to build at `https://oculix.io/skills/career-coach`
1. One-line promise and a sample output (fictional or an approved anonymized one; no customer claims).
2. Free vs full comparison table (use the two lists above).
3. Packages table, each row with its own Stripe Payment Link button:

| Package | For | Price |
|---|---|---|
| Full | one person or team, internal use | **[price to be decided]** |
| Consultant / agency | client engagements | **[price to be decided; optional]** |

4. License summary per package, refund policy, update policy, install steps, "what it will not do" limits.
5. Support contact. Prices above are placeholders to test, not validated demand.

See `../UPGRADE-WORKFLOW.md` and `../upgrade-kit/` for the funnel, config, page generator and Stripe checklist.
