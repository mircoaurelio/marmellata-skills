# Automazioni

Qui va solo quello che parte **senza una persona**: un altro programma (Make, ClickUp,
un orario su un server) chiama Claude. Consuma crediti API, con una chiave dell'agenzia.
Quello che una persona chiede a Claude in chat resta nell'abbonamento e non sta qui.

Prima di partire serve un responsabile delle automazioni (domanda aperta nella mappatura).

## Dal backlog, il primo blocco
| ID | Cosa | Tipo | Ore/mese stimate | Prerequisiti |
|---|---|---|---|---|
| A12 | Controllo automatico prima della review su PED e contenuti | Automazione | 6 | PED in formato uniforme |
| A14 | Mail di consegna PED da template e dati ClickUp | Automazione | 5 | Nomi task coerenti |
| A20 | Dashboard di stato PED con avvisi sulle scadenze del ciclo | Automazione | 2 | Nomi e date task coerenti |
| A07 | Verbali e action point dalle call, con task ClickUp | AI + automazione | 11 | Standardizzare il test esistente |

## Dopo
| ID | Cosa | Prerequisiti |
|---|---|---|
| A08 | PED approvato → Metricool | API Metricool, PED uniforme (colonna Stato) |
| A02 | Report mensile social + ADV con commento | API Metricool, Meta, Google Ads |
| A05 | Avvisi sulle campagne ADV (CPA, spesa, frequenza) | API piattaforme ADV |

Una cartella per automazione: `automazioni/<id>-<nome>/` con README (cosa fa, cosa la fa partire,
chi la mantiene, quanto costa al mese) e il codice o lo scenario esportato.
Le chiavi API non vanno mai nella repo.
