# Measured results of the live probes

Run on 2026-11-23 against the `cub-staging` registration in the dev tenant, site `cub-staging`. No secret or token value is recorded here.

| Probe | Identity | Result |
|---|---|---|
| `live-readonly.ts` | app (certificate) | 5 of 5 steps passed |
| `live-writes.ts` | app (certificate) | 9 of 10 passed. The passing steps include the small upload, the 9 MiB upload and the preview URL. The tenth failed on a test-pattern bug (the conflict message says "already exists"); the pattern is fixed and the step was not rerun |
| `live-delegated.ts` | Agent.Smith (PKCE, certificate, headless sign-in with TOTP) | 9 of 9 passed: sign-in, `/me`, list drive, scratch folder, inbox read, send one mail with an attachment to self, arrival, save the attachment to the drive, cleanup |
| `live-sharing.ts` | Agent.Smith | Passed: organization view link created, listed with scope organization, revoked. The anonymous link was refused by the tenant ("sharing has been disabled on this site"). Invite measured 2026-11-30 (JM ruling that day), the signed-in test account itself as recipient, role read, no mail sent: Graph accepted, 1 granted 0 failed, and a new direct read grant appeared (permission entries 3 → 4); removing that grant as the same account was refused 403 `accessDenied` (deleting the scratch folder removed it); the same account still creates and revokes an organization link on the file (unchanged). Cause of the refusal not established: the account's permission level on the site, or that an account cannot remove its own grant — neither tested. Not proven: an invite to a different person and a revoke by a site owner (PLAN-1 item 6 stays open on those two) |

## Prerequisites found (what the E50 account needed)

- Two delegated mail permissions on the registration (`Mail.ReadWrite`, `Mail.Send`).
- An Exchange license on the test user (it had no mailbox).
- Membership of the SharePoint site for the test user.
- The registration held broad delegated SharePoint permissions (`Sites.FullControl.All`, `Sites.ReadWrite.All`, `AllSites.FullControl`), wider than the plan's `Sites.Selected`. Consent for the three was revoked and the rows removed on 2026-11-30 (JM ruling 2026-11-30). A first attempt that day revoked the consent only; a later "Grant admin consent" click granted the three again because the rows were still listed, so revoking consent alone was not enough here. The final read that day found 11 permissions on the registration (8 delegated and 2 application on Microsoft Graph, 1 application on SharePoint) and none of the three. The consent grants hold none of the three, and the delegated token carries `Files.ReadWrite.All` and none of the three. `live-delegated.ts` passed 9 of 9, and `live-sharing.ts` repeated its 2026-11-23 result (organization link created, listed, revoked; anonymous link refused by the tenant; invite by email not run).

## Notes

- The attachment size Graph reports includes encoding overhead.
- Nothing was run for matter restriction, change subscriptions (needs a public HTTPS endpoint), calendar, the Redis token store or the preview iframe.
- Run from `m365/spike`: `bun probe/<name>.ts`. Variable names used: `SP_TENANT_ID`, `SP_APP_CLIENT_ID`, `SP_APP_CERT_THUMBPRINT`, `SP_APP_CERT_KEY`, `SP_SITE_ID`, `SP_DRIVE_ID`, `QA_AGENT_SMITH_UPN`, `QA_AGENT_SMITH_PASSWORD`, `QA_AGENT_SMITH_TOTP_SECRET`, `PROBE_SCRATCH`.

## Alignment with cub

From the research in `m365/` read against csf-research's cub evidence (not from a probe run): cub is aligned with the spike only on SharePoint sync. Graph mail, calendar, per-user tokens, change notifications and sharing are absent in cub; mail exists only as indexing of `.msg` and `.eml` files filed in SharePoint (cub `src/lib/sharepoint/email-indexer.ts`).
