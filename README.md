# Gmail OAuth Email-Keying Research

In April 2026 a code-search query over Sourcegraph's public code index matched 124 repositories where Google sign-in code references `email` next to a user lookup. The query was looking for code that uses email where the stable `sub` claim belongs. Three were read by hand. The 124 is a count of pattern matches, not of confirmed vulnerabilities.

> **Correction, 24 December 2026.** This README and the report page were corrected on 24 December 2026. The earlier version put severity labels on named projects that had only matched a search pattern and had not been verified, and it presented one project, PostHog, as affected when that finding was a false positive. It also described the 124 as affected repositories, gave the size of the search index as the scope of the audit, quoted a false-positive rate from a sample too small to support one, and gave 13 April 2026 as the publication date (the first publication was 16 April 2026). Those statements have been removed or reworded. Projects that were named without being verified have been removed from this README and the page. The related tool, [authdrift](https://github.com/Neelagiri65/authdrift), was archived on 25 December 2026, and so was this repository: both are read-only. A guide to the fix is at [nativerse-ventures.com/oauth-sub-claim](https://nativerse-ventures.com/oauth-sub-claim).

**Full report with tables, project status, and methodology:** https://neelagiri65.github.io/gmail-oauth-research/

## Summary

- **Scope:** a code-search query over Sourcegraph's public index (non-archived, non-forked repositories), April 2026
- **Findings:** 124 repositories matched the search pattern; three were read by hand
- **Ecosystems:** Passport.js (73), Ruby/OmniAuth (19), NextAuth (17), Python/Django (15)
- **Verified or fixed:** CircuitVerse (open; `from_omniauth` looks users up by email only, `uid` is stored but not used for lookup; read from code, not reproduced), ztnet (fixed upstream on 14 April 2026, [PR #884](https://github.com/sinamics/ztnet/pull/884)), gogcli (reported separately; fixed upstream on 28 April 2026)
- **Withdrawn:** PostHog (retracted; the finding was a false positive), LibreChat (not a vulnerability)
- **Not named:** the other matched repositories are not named here
- **Reference implementation:** cal.com (41K stars), when read in April 2026, looked users up in its sign-in callback by provider and Google account ID (the `sub` value) and updated the stored email when the address changed. It matched the query and is still counted in the 124.

## Why this matters

On 31 March 2026 Google began letting users in the US change their Gmail address. Many OAuth integrations treat `email` as a stable unique identifier. It is not one. The `sub` claim in the OIDC ID token is the stable identifier.

Google's guidance for developers ([Google Developers Blog, 2 April 2026](https://developers.googleblog.com/en/supporting-google-account-username-change-in-your-app/)) describes two cases. While the grant a user gave an app before the change is active, Google keeps sending the old address. After the user revokes that grant, the next sign-in returns the new address, which Google says "may cause" duplicate accounts in an app that looks users up by email. The `sub` claim does not change in either case.

## Methodology

Sourcegraph public code search, April 2026. Non-archived, non-forked repositories only. Library-specific patterns in each ecosystem. Three were read by hand in April 2026: cal.com, LibreChat and one small project that is not named here. For this correction, PostHog, LibreChat and CircuitVerse were re-read in December 2026. No error rate is given for the rest: the sample is too small to support one, and one of the reports filed from this work (PostHog) was wrong.

Full methodology section in the [report](https://neelagiri65.github.io/gmail-oauth-research/).

## What to do

1. Switch your primary identity key to `sub` (or `googleId` / `profile.id` depending on your library). Email becomes a display field.
2. Search your own sign-in code for user lookups by email. [authdrift](https://github.com/Neelagiri65/authdrift) is a small set of Semgrep rules for this pattern in JavaScript, TypeScript and Python. It has no Ruby rule. A finding is a place to review, not a confirmed vulnerability.
3. Audit code generators and scaffolds. If you scaffolded from a template whose auth handler looks users up by email, your project may have the same pattern.

## Related

- Semgrep ruleset (archived 25 December 2026): [authdrift](https://github.com/Neelagiri65/authdrift)
- Full essay on the rename cascade: [Google Externalised the Cost of Renaming Gmail](https://nativerse-ventures.com/gmail-rename-cascade)

## Author

Srinathprasanna Shanmugam · [LinkedIn](https://www.linkedin.com/in/srinathprasanna/)

Published 16 April 2026. Corrected 24 December 2026.
