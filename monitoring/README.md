<!-- lawwatch: written from data/checks by the check trail; edit the records, not this page -->

# Monitoraggio: che cosa si legge e con quale esito

[English](README.en.md)

Come global-law monitora ogni paese: [global-law monitoring/](https://github.com/lexifina/global-law/tree/main/monitoring). Questa pagina fa lo stesso per Sardegna soltanto: ogni lettura di una fonte ufficiale, quando è avvenuta e con quale esito (atti aggiunti, modificati e rimossi). La forma leggibile dalle macchine è [data/checks/](../data/checks/) (JSON Lines, schema `lexifina-check/1`), in `git log` come commit `Kind: check`, e mese per mese in [checks/](checks/).

**Ultimo controllo:** 2026-11-24 00:41 UTC, Banca dati giuridica (Regione Autonoma della Sardegna): 114 indirizzi letti; 0 aggiunti, 0 modificati, 0 rimossi; modifiche trovate; 119 non pubblicati, di cui 0 senza motivo.

## Fonti

| Fonte | Cartelle | Frequenza | Ultimo controllo riuscito | Ultimo esito | Stato |
| --- | --- | --- | --- | --- | --- |
| [Banca dati giuridica (Regione Autonoma della Sardegna)](https://leggiregionali.regione.sardegna.it/) | `lr-<year>-<number>/` | ogni giorno | 2026-11-24 00:41 UTC | modifiche trovate | sorvegliata: le leggi abrogate per intero e quelle che i lettori del costruttore non confermano restano fuori, come nella costruzione; nessuna seconda via ufficiale legge i testi (l'/api del visualizzatore del BURAS è escluso dal suo robots.txt), quindi la verifica è il secondo lettore indipendente del costruttore su un nuovo scaricamento |

## Gli ultimi 30 giorni

| Inizio (UTC) | Fonte | Letti | Aggiunti | Modificati | Rimossi | Non pubblicati (senza motivo) | Esito | Commit |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| [2026-11-24 00:35](checks/2026-11.md#it-sardegna-leggi-20261124t003530z) | sardegna-leggi | 114 | 0 | 0 | 0 | 119 (0) | modifiche trovate | [7](https://github.com/lexifina/italy-sardinia-law/compare/ed7861be0ebc...babae2cacb69) |

## Verificalo da te

```
python tools/checktrail.py                      # l'ultimo controllo di ogni fonte
python tools/checktrail.py --day 2026-11-23     # tutti i controlli di un giorno
python tools/checktrail.py --act <id>           # quando un atto è stato visto e pubblicato
git log --grep='^Kind: check' --format='%ci %s'  # i controlli nella cronologia
```

Ha valore legale solo la pubblicazione ufficiale; i testi qui sono copie per la lettura e la ricerca.
