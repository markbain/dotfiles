## Passwords and access details go by secrets.bain.design

Every password, login or access detail the studio hands over - to a client, a contractor or
anyone else - goes as a **one-time link on https://secrets.bain.design/** (Onetime Secret, EU,
on Bain Design's domain). Never in an email body, an Asana task or comment, a chat message, a
Google Doc or a Dropbox file. Not the public onetimesecret.com either: older plans that name it
are out of date.

**Making links.** One link per secret, or per person when one person gets a batch (a whole
mailbox list can go in one link). Use the script rather than calling the API by hand:

```bash
python3 /media/data/dev/bain-studio/studio/tools/secret-links/secret_links.py IN.csv OUT.csv \
    [--only LABEL ...] [--ttl-days 7] [--dry-run]
```

`IN.csv` must be mode 600, with a header and a `password` column. Credentials are
`ONETIME_SECRET_USER` / `ONETIME_SECRET_KEY` in `bain-studio/studio/.env`. Full reference:
`bain-studio/docs/utilities/secret-links.md`. Creating links needs no further sign-off.

**Sending links.** The link goes in a Gmail draft that Mark sends, per
`never-send-on-marks-behalf.md`. Never use the service's own "email the recipient" option.
Give Mark the receipt (`/private/...`) URL too, so he can check whether it was opened or burn it.
Never open a secret link to test it: revealing it uses it up.

**Receiving secrets.** Point the client to the incoming secrets form on secrets.bain.design.
Never ask for a password by email, Asana or chat.

**Never print a secret** in a reply, a log, a commit or a shell argument (`ps` shows
arguments). Pass it by file or stdin. Generated passwords live in mode-600 files outside any
repo, and those files are not copied into Dropbox or a document.

**If a list leaks** (pasted into a shared doc, sent in plain email), treat every password in it
as burned: regenerate the batch, send new links, and reset any account already set from it.

Written 2026-12-11, at Mark's request. The convention was set on 2026-12-03 but lived only in
one project's memory, so other sessions did not know it.
