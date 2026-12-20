# Politica di sicurezza

## Segnalare una vulnerabilità

Se trovi un problema di sicurezza nell'assistente 5-5-5, nel sito
[555.futbol](https://555.futbol) o in una repo dell'organizzazione,
**non aprire una issue pubblica**: segnalalo in privato con una
[segnalazione di sicurezza](https://github.com/5-5-5-Fantacalcio/feedback/security/advisories/new)
nella repo feedback. La vedono solo i manutentori.

Per esempio:

- entrare nell'assistente senza invito o con i permessi di un altro utente,
  o leggere le conversazioni di qualcun altro;
- far uscire chiavi, token o password;
- far eseguire all'assistente azioni che non dovrebbe (scrivere sul database,
  leggere file, chiamare servizi), anche attraverso istruzioni nascoste in
  pagine web o documenti (prompt injection);
- aggirare i limiti di domande o di consumo.

Nella segnalazione includi:

- i passi per riprodurre il problema;
- l'impatto che ritieni possa avere;
- la versione (nel piè della barra laterale dell'app);
- se possibile, una proposta di correzione.

Per gli esempi usa i [dati demo](https://github.com/5-5-5-Fantacalcio/555-demo-data):
i dati reali della lega non vanno mai in una segnalazione, per quanto privata.

## Versioni supportate

Le correzioni di sicurezza vanno sull'ultima versione rilasciata, quella che
gira sul server. Le versioni precedenti non ricevono correzioni.

## Cosa non è in ambito

- Vulnerabilità nei servizi di terze parti usati dal progetto (provider del
  modello, hosting, librerie, CDN): vanno segnalate ai rispettivi progetti.
- Risposte sbagliate o imprecise dell'assistente che non mettono a rischio
  dati o accessi: sono bug, e vanno in una
  [issue normale](https://github.com/5-5-5-Fantacalcio/feedback/issues/new/choose).
