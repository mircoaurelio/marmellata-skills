# Marmellata Lab

Agenzia di comunicazione italiana: social, shooting foto e video, ADV, grafica, email marketing, siti.
Questa repo è l'area di lavoro del team. Rispondi in italiano.

## Dove trovi cosa
- Come lavora l'agenzia (ruoli, giro di approvazione, stati del PED, cicli): skill `contesto-marmellata`.
- Ogni cliente ha una cartella in `clienti/` con `CLIENTE.md`. Prima di lavorare per un cliente, leggilo.
- Indice clienti: @clienti/README.md
- Automazioni e backlog: `automazioni/README.md`.

## Regole valide ovunque
- Claude prepara, una persona approva: ogni file che produci è una bozza
  (skill `bozza-da-approvare`, colonna Stato = Da approvare). Non scrivere mai "Approvato".
- Al cliente scrive solo l'account: per il resto prepara bozze.
- Non inventare dati, prezzi, date o prodotti. Se mancano, chiedi o segnalali.
- Mai fee, preventivi o dati personali nei file della repo.
- Claude non è collegato ad Ads Manager: per l'ADV si lavora dagli export.
- I testi per i clienti passano dalla skill `segnali-ai` prima della consegna.

## Dove salvare
- File di lavoro di un cliente: `clienti/<cliente>/lavori/<aaaa-mm>/`,
  con il nome `[tipo]-[cliente]-[aaaa-mm]-DA-APPROVARE.xlsx`.
- Non sovrascrivere file in `clienti/<cliente>/file/` senza che te lo chiedano.
