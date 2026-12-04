# Security policy

## Supported versions

uSync.Complete ships one release line per Umbraco major and follows the
[Jumoo support lifecycle](https://docs.jumoo.co.uk/SupportLifecycles). A version gets all
fixes until its end of standard support, security fixes only from then until its end of
life, and nothing after that.

| Version | Standard support ends | Security fixes end |
| --- | --- | --- |
| 19.x | June 2027 | December 2027 |
| 18.x | December 2026 | June 2027 |
| 17.x | November 2027 | November 2028 |
| 13.x | December 2025 | December 2026 |
| Older | Ended | Ended |

Security fixes are free for every version inside its support period, and never need an
active licence.

## Reporting a vulnerability

Please report security problems privately. Don't open a public issue in this repo.

The packages are public on nuget.org, so we want to have a fix ready before anything is
written down where everyone can read it.

Email **security@jumoo.co.uk** with:

- the package and version affected
- what the problem is and what an attacker could do with it
- steps to reproduce it, or a proof of concept

### What to mention

uSync.Complete moves content and settings between Umbraco installations, so a few areas get
looked at ahead of everything else. Please say if the issue touches:

- **Server-to-server transfer.** How uSync.Publisher authenticates a push or pull between
  sites, or anything that lets one site read from or write to another it shouldn't.
- **Licensing.** Anything that gets round licence validation or domain checks.
- **Import handling.** A crafted sync pack, snapshot or export archive that causes path
  traversal, arbitrary file write, or code execution when imported.
- **Backoffice authorisation.** A management API endpoint that runs without the user group
  or language permissions it should require.
- **Restore points and file syncing.** Anything that reads or writes outside the intended
  content and settings folders.

If the issue only affects a backoffice client package (`uSync.*.Client`) and not the server
side, say so. Those ship separately and the fix lands in a different place.

## What happens next

1. We acknowledge your report within a few working days.
2. We confirm the problem, work on a fix, and keep you updated.
3. We agree a disclosure date with you, release the fix for every supported version it
   affects, and publish a GitHub security advisory. We credit you unless you would rather
   we didn't.
