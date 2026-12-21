<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dash-dark.svg">
    <img src="assets/wordmark-dash-light.svg" alt="5-5-5" width="280">
  </picture>
</p>

<p align="center">
  <b>Il mister che sa a chi chiedere.</b><br>
  L'assistente AI in chat per la lega di fantacalcio.
</p>

<p align="center">
  <a href="https://555.futbol">555.futbol</a>
</p>

---

**5-5-5** è un assistente in chat per una lega di fantacalcio di Serie A. Si
chiama **Oronzo**, risponde in italiano e in inglese e gira ogni domanda allo
specialista giusto del suo staff.

| | |
|---|---|
| **Regole** | Il regolamento della lega e quelli ufficiali Fantacalcio e Mantra, con la citazione del passaggio esatto. |
| **Dati** | Voti, fantavoti, quotazioni, partite, classifiche, storico dal 2016, probabili formazioni e statistiche avanzate. |
| **Decisioni** | Formazione ottimale con un modello predittivo, chi comprare, piano d'asta, scambi, calendario, notizie dal web. |

## Lo staff

Oronzo non tocca i dati: chiama sette specialisti, ognuno con le sue
istruzioni e i suoi tool, e mette insieme le risposte.

**Arbitro** · **Statistico** · **Analista partite** · **Direttore sportivo** ·
**Allenatore** · **Previsore** · **Scout**

## Sotto il cofano

- **Agenti** con l'OpenAI Agents SDK: un orchestratore e sette specialisti,
  32 tool e 9 skill.
- **RAG** sui regolamenti: ricerca ibrida (ChromaDB + BM25 con Reciprocal Rank
  Fusion), il regolamento della lega prevale sugli altri.
- **Modelli predittivi**: fantavoti attesi e partite con Poisson mescolato con
  le quote, il resto della stagione simulato 10.000 volte.
- **MCP**: tool, schema del database e regolamenti esposti con il Model Context
  Protocol.

## Il nome

Il prodotto si chiama 5-5-5 e l'assistente Oronzo: tutti e due vengono da
«L'allenatore nel pallone», dove Oronzo Canà allena la Longobarda con il suo
improbabile 5-5-5. Il film l'ho guardato tante volte e il nome del modulo suona
come quello di un'app di calcio. Oronzo ha uno staff e, come tutti i grandi
mister, gira ogni domanda agli specialisti e mette insieme le risposte per
ottenere il risultato migliore.

> «C'è 4-5-1 o 4-4-2, io invece uso una cosa diversa: il 5-5-5.»

## I dati

L'assistente è riservato alla lega e si entra su invito. I dati della lega
restano dentro l'assistente e non vengono pubblicati: per sviluppare e mostrare
c'è un [dataset demo](https://github.com/5-5-5-Fantacalcio/555-demo-data) con
valori inventati.

## Le repository

| | |
|---|---|
| [**feedback**](https://github.com/5-5-5-Fantacalcio/feedback) | Bug, proposte e [Discussions](https://github.com/5-5-5-Fantacalcio/feedback/discussions): il posto dove parlare di 5-5-5. |
| [**roadmap**](https://github.com/5-5-5-Fantacalcio/roadmap) | Cosa è appena uscito, cosa arriva e cosa è in programma. |
| [**555-design**](https://github.com/5-5-5-Fantacalcio/555-design) | L'identità visiva: i token CSS di colori, bordi e ombre adesive. |
| [**555-demo-data**](https://github.com/5-5-5-Fantacalcio/555-demo-data) | Un campionato di fantasia simulato: 31 tabelle con la struttura dei dati veri. |

Il codice dell'assistente è privato.

## Partecipa

Hai trovato un bug o hai un'idea? [Apri una issue](https://github.com/5-5-5-Fantacalcio/feedback/issues/new/choose)
o scrivi nelle [Discussions](https://github.com/5-5-5-Fantacalcio/feedback/discussions).
Prima leggi il [codice di condotta](https://github.com/5-5-5-Fantacalcio/.github/blob/main/CODE_OF_CONDUCT.md)
e, per i problemi di sicurezza, la [politica di sicurezza](https://github.com/5-5-5-Fantacalcio/.github/blob/main/SECURITY.md).
