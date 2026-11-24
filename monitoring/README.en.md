<!-- lawwatch: written from data/checks by the check trail; edit the records, not this page -->

# Monitoring: what is read and what came of it

[Italiano](README.md)

How global-law monitors every country: [global-law monitoring/](https://github.com/lexifina/global-law/tree/main/monitoring). This page is the same for Sardinia only: every time an official source is read, when, and what came of it (acts added, changed and removed). The machine-readable form is [data/checks/](../data/checks/) (JSON Lines, schema `lexifina-check/1`), in `git log` as `Kind: check` commits, and month by month in [checks/](checks/).

**Last check:** 2026-11-24 00:41 UTC, Banca dati giuridica (Regione Autonoma della Sardegna): 114 addresses read; 0 added, 0 changed, 0 removed; changes found; 119 not published, 0 of them with no reason.

## Sources

| Source | Folders | How often | Last successful check | Last result | State |
| --- | --- | --- | --- | --- | --- |
| [Banca dati giuridica (Regione Autonoma della Sardegna)](https://leggiregionali.regione.sardegna.it/) | `lr-<year>-<number>/` | daily | 2026-11-24 00:41 UTC | changes found | watched: the laws repealed in full and those the builder's readers cannot confirm stay out, as in the build; no second official route reads the texts (the BURAS viewer's /api is closed by its robots.txt), so the audit is the builder's independent second reader on a fresh download |

## The last 30 days

| Started (UTC) | Source | Read | Added | Changed | Removed | Not published (no reason) | Result | Commits |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| [2026-11-24 00:35](checks/2026-11.md#it-sardegna-leggi-20261124t003530z) | sardegna-leggi | 114 | 0 | 0 | 0 | 119 (0) | changes found | [7](https://github.com/lexifina/italy-sardinia-law/compare/ed7861be0ebc...babae2cacb69) |

## Check it yourself

```
python tools/checktrail.py                      # the latest check of every source
python tools/checktrail.py --day 2026-11-23     # every check of a day
python tools/checktrail.py --act <id>           # when an act was seen and published
git log --grep='^Kind: check' --format='%ci %s'  # the checks in the history
```

Only the official publication has legal force; the texts here are copies for reading and searching.
