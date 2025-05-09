# Triage

Il triage serve a classificare le issues:
* se è urgente (vedi [Definizione di urgente](https://github.com/OCA/l10n-italy/wiki/Gestione-issues#definizione-di-urgente)), avrà l'etichetta [hotfix](https://github.com/OCA/l10n-italy/labels/hotfix);  
impostare anche [no stale](https://github.com/OCA/l10n-italy/labels/no%20stale) per evitare che diventi [stale](https://github.com/OCA/l10n-italy/labels/stale), (vedi [Stale](#Stale))
* altrimenti avrà l'etichetta [triaged](https://github.com/OCA/l10n-italy/labels/triaged)

Le issue di cui va fatto triage sono quindi tutte quelle che non hanno nessuna di queste etichette, e si possono recuperare con il link https://github.com/OCA/l10n-italy/issues?q=is%3Aissue+is%3Aopen+-label%3Atriaged+-label%3Ahotfix.

## Definizione di urgente

 - Se è relativa a test automatici rossi, è urgente
 - Se è relativa a importi monetari sbagliati, è urgente
 - Se è stata rilasciata per l'altra versione supportata (vedi [Allineamento versioni](https://github.com/OCA/l10n-italy/wiki/Gestione-issues#allineamento-versioni)), è urgente
 - Se c'è un workaround, non è urgente

# Stale

L'azione periodica https://github.com/OCA/l10n-italy/actions/workflows/stale.yml imposta l'etichetta [stale](https://github.com/OCA/l10n-italy/labels/stale) quando le issues/PRs rimangono inattive per diverso tempo.

Per evitarlo, impostare l'etichetta [no stale](https://github.com/OCA/l10n-italy/labels/no%20stale).

Impostiamo questa etichetta sulle issues urgenti (vedi [Triage](#Triage)) e sulle issues che servono a tenere allineate le versioni.

# Allineamento versioni

Il PSC OCA Italia è interessato a tenere allineate le versioni supportate (vedi https://github.com/OCA/l10n-italy/wiki/Team-di-sviluppo#linee-guida-gestione-versioni).

## Proposta di gestione tramite issues dedicate

Ogni problematica ha una sua issue, detta _issue di tracciamento_, che serve per:
* evidenziare che la problematica è ancora aperta per una versione supportata, anche dopo essere stata risolta per un'altra versione;
* discussioni di carattere puramente funzionale;
* organizzazione delle PR esistenti (anche più di una per versione) che risolvono la problematica;

Per identificare e prioritizzare queste issues e le loro soluzioni, usare le etichette [needs porting](https://github.com/OCA/l10n-italy/labels/needs%20porting) e [is porting](https://github.com/OCA/l10n-italy/labels/is%20porting).

Visto che è l'allineamento delle versioni è una priorità, nelle issues insieme all'etichetta [needs porting](https://github.com/OCA/l10n-italy/labels/needs%20porting) aggiungiamo anche [hotfix](https://github.com/OCA/l10n-italy/labels/hotfix) (vedi [Triage](#Triage)).

Nelle PR l'etichetta [is porting](https://github.com/OCA/l10n-italy/labels/is%20porting) serve a prioritizzare le PR che hanno una correzione già mergiata in un'altra versione: serve prioritizzarle perché ci interessa mantenere le versioni allineate.

Con queste etichette sarà possibile capire cosa c'è da portare e cosa è stato portato, ad esempio:
- PRs sulla `16.0` che sono porting da un'altra versione: https://github.com/OCA/l10n-italy/pulls?q=is%3Apr+is%3Aopen+base%3A16.0+label%3A%22is+porting%22.
- PRs sulla `14.0` che sono porting da un'altra versione: https://github.com/OCA/l10n-italy/pulls?q=is%3Apr+is%3Aopen+base%3A14.0+label%3A%22is+porting%22.
- Issues risolte per una versione, da portare a `16.0`: https://github.com/OCA/l10n-italy/issues?q=is%3Aopen+label%3A%22needs+porting%22+label%3A16.0.
- Issues risolte per una versione, da portare a `14.0`: https://github.com/OCA/l10n-italy/issues?q=is%3Aopen+label%3A%22needs+porting%22+label%3A14.0.

### Come usare le nuove etichette
Quando la PR per `14.0` viene mergiata, nella _issue di tracciamento_ c'è da:

- rimuovere [14.0](https://github.com/OCA/l10n-italy/labels/14.0)
- aggiungere:
  - [needs porting](https://github.com/OCA/l10n-italy/labels/needs%20porting);  
  - [no stale](https://github.com/OCA/l10n-italy/labels/no%20stale) per evitare che diventi [stale](https://github.com/OCA/l10n-italy/labels/stale), (vedi [Stale](#Stale));
  - [hotfix](https://github.com/OCA/l10n-italy/labels/hotfix) per dare priorità (vedi [Triage](#Triage)).

Quando verrà aperta la PR per `16.0` (o se esiste già), deve avere [is porting](https://github.com/OCA/l10n-italy/labels/is%20porting).