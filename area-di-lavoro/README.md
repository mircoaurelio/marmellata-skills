# Area di lavoro · modello

Il modello vuoto della repo di lavoro di Marmellata Lab, da copiare in una repo **privata**.
Qui non ci sono dati dei clienti: quelli vanno solo nella copia privata.

```
area-di-lavoro/
├─ CLAUDE.md                 chi siamo e regole valide ovunque (lo legge Claude)
├─ .claude/
│  ├─ settings.json          attiva il plugin marmellata da questa repo
│  └─ rules/clienti.md       regole che valgono solo dentro clienti/
├─ clienti/
│  ├─ README.md              indice dei clienti
│  └─ _template/             CLIENTE.md, changelog.md, file/
└─ automazioni/README.md     quello che parte da solo (crediti API), con un responsabile
```

## Come si usa
1. Crea una repo privata e copia dentro il contenuto di questa cartella.
2. Per ogni cliente copia `clienti/_template/` e compila `CLIENTE.md`.
3. Apri la cartella con Claude Code e accetta la richiesta di fiducia:
   il plugin `marmellata` si attiva da `.claude/settings.json`.

Regole: mai fee, preventivi, contratti o dati personali nella repo. Ogni modifica a un
`CLIENTE.md` va annotata in `changelog.md`.
