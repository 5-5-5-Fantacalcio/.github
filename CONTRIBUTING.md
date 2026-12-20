# Come contribuire

Grazie per l'interesse verso 5-5-5. L'assistente è riservato alla lega, ma
segnalazioni, idee e contributi alle repo pubbliche sono benvenuti.

## Dove va cosa

| Vuoi… | Vai su |
|---|---|
| segnalare un bug dell'assistente o del sito | una issue in [feedback](https://github.com/5-5-5-Fantacalcio/feedback/issues/new/choose) |
| proporre una funzione | una issue in [feedback](https://github.com/5-5-5-Fantacalcio/feedback/issues/new/choose), dopo aver guardato la [roadmap](https://github.com/5-5-5-Fantacalcio/roadmap) |
| fare una domanda o discutere un'idea | le [Discussions](https://github.com/5-5-5-Fantacalcio/feedback/discussions) |
| segnalare una vulnerabilità | una [segnalazione privata](https://github.com/5-5-5-Fantacalcio/feedback/security/advisories/new), mai una issue (vedi [SECURITY.md](SECURITY.md)) |
| correggere i token di stile | una pull request su [555-design](https://github.com/5-5-5-Fantacalcio/555-design) |
| correggere il dataset demo | una issue o una pull request su [555-demo-data](https://github.com/5-5-5-Fantacalcio/555-demo-data) |

Il codice dell'assistente non è pubblico: le proposte che lo riguardano
passano dalle issue di feedback.

## Prima di scrivere

- Leggi il [Codice di condotta](CODE_OF_CONDUCT.md), in particolare la
  parte sui dati: **negli esempi e negli screenshot solo dati demo**, mai
  rose, formazioni o conversazioni della lega.
- Cerca tra le issue e le discussioni aperte: forse qualcuno ne ha già
  parlato.
- Niente chiavi, token, password o dati personali, nemmeno parziali.

## Pull request

- Una pull request per un cambiamento, piccola quanto basta.
- I commit seguono [Conventional Commits](https://www.conventionalcommits.org/it/),
  in italiano: `tipo(ambito): cosa cambia`, poi il perché.

  | Tipo | Quando |
  |---|---|
  | `feat` | una funzione nuova |
  | `fix` | una correzione |
  | `docs`, `test`, `refactor`, `ci`, `chore` | il resto |
  | `feat!` o `BREAKING CHANGE:` | chi usa la repo deve intervenire |

- Le versioni seguono il [Semantic Versioning](https://semver.org/lang/it/).
- Proponendo una modifica accetti che sia distribuita con la licenza della
  repo in cui la proponi.
