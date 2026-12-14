# Marmellata Lab · skill per Claude

Il metodo di lavoro di Marmellata Lab, pronto da installare in Claude.
Contiene un plugin, `marmellata`, con quattro skill:

| Skill | Cosa fa |
|---|---|
| `contesto-marmellata` | Ruoli, giro di approvazione, stati del PED, cicli del calendario, regole sui dati |
| `bozza-da-approvare` | Ogni file Excel esce come bozza: colonna Stato = Da approvare |
| `segnali-ai` | Rivede i testi in italiano e toglie i segnali di scrittura AI |
| `progetto-cliente` | Crea o controlla il progetto Claude di un nuovo cliente |

Qui c'è solo il metodo. I dati dei clienti restano nei progetti Claude del team, non in questa repo.

## Come si installa

**Se usi Claude dal sito o dall'app** non devi fare niente: lo attiva l'Owner del team
per tutti, da *Impostazioni organizzazione › Plugin*, aggiungendo questa repo
(`mircoaurelio/marmellata-skills`). Da lì arriva anche su Cowork e su Claude Code.

**Se usi Claude Code** e l'Owner non l'ha ancora attivato, scrivi in Claude Code:

```
/plugin marketplace add mircoaurelio/marmellata-skills
/plugin install marmellata@marmellata-lab
```

oppure incolla a Claude Code il link di questa repo e chiedigli di installarla.

**Una skill sola, a mano:** scarica la cartella della skill da `plugins/marmellata/skills/`,
comprimila in zip e caricala da *Impostazioni › Capabilities › Skills*.

## Area di lavoro
La cartella [`area-di-lavoro/`](area-di-lavoro/) è il modello vuoto della repo privata di lavoro:
`CLAUDE.md`, impostazioni e regole in `.claude/`, una cartella per cliente con `CLIENTE.md`,
e `automazioni/`. Si copia in una repo privata e si compila: i dati dei clienti non vanno mai qui.

## Quando cambia qualcosa
Si modifica la skill qui, si alza `version` in `plugins/marmellata/.claude-plugin/plugin.json`
e gli aggiornamenti arrivano a tutti. Una persona del team è responsabile di questa repo.

Presentazione del corso: https://mircoaurelio.github.io/marmellata/
