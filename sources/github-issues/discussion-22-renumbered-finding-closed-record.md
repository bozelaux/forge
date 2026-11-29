# GitHub discussion #22: A renumbered finding's old `closed` record resolves another finding of the same number

Source: https://github.com/pche-broken-artist/forge-of-thought/discussions/22  
Author: bozelaux  
Opened: 2026-11-29  
Category: Ideas  
State at download: open, 0 comments, downloaded 2026-11-29

POS.0220 settles two items with one number: the younger takes a new number with a `changed` record and its `Was`, and its citations are corrected. POS.1790 keeps the records of both sides of a merge under their own numbers, and a record is never rewritten.

Together they leave one case open. When the renumbered item is a finding (or a challenge, a brief's mining state, anything whose state the ledger reads from its newest record), the side merged second carries a `closed` record under the old number. After the merge that record is the newest one for the *other* side's finding of the same number, so the ledger shows that finding resolved by a resolution that is not its own, and shows the renumbered finding open.

I met it porting the SAD branch onto `main` (forge intent 7.26): four of `main`'s findings, FND.4390, FND.4410, FND.4440 and FND.4450, read the branch's resolutions. I settled it within the rules by appending restating records at the new version: one `closed` record for each renumbered finding under its new number, and one for each of `main`'s findings giving back its own resolution.

The idea: POS.0220 could say this step itself — at a renumbering, every record of state the renumbered item had under its old number is restated under the new one, and the other item's state is restated where the old record now shadows it, so that whoever settles a clash does it as part of the renumbering and not only when a check happens to notice.
