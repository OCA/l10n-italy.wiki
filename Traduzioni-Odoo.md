# Traduzione di Odoo
All'interno del codice sorgente Odoo, tutti i termini traducibili (termini principali) sono scritti in lingua inglese internazionale (codice lingua en_US). L'amministratore di una istanza Odoo può caricare lingue supplementari dalle traduzioni ufficiali. In questo modo verranno caricate nel database le traduzioni che corrispondono a tutti i moduli installati, che saranno utilizzate per sostituire i termini inglesi predefiniti nell'interfaccia dell'applicazione per gli utenti che modificheranno la scelta della lingua.

Il modo più semplice per tradurre Odoo è usare l'interfaccia di traduzione dedicata su Transifex. Per prima cosa leggere la documentazione generale di Transifex, contiene indicazioni molto importanti per i novelli traduttori.

## Tradurre con Transifex
Transifex fornisce un'interfaccia web per le traduzioni le cui funzionalità principali sono:

* è basato su web, è accessibile da dovunque e da chiunque e non richiede alcuna competenza da sviluppatore
* fornisce una memoria di traduzione che permette di tradurre automaticamente termini simili presenti in altri moduli o versioni
* offre funzionalità di revisione collaborative, consentendo di indicare i termini che devono essere revisionati dagli altri traduttori
* sincronizzato automaticamente con i file sorgenti (.pot) che contengono le traduzioni, elimina la necessità di aggiornamenti manuali

![](https://user-images.githubusercontent.com/564822/44791036-05c9dd80-aba1-11e8-8918-b6372ceebbb7.png)

Dopo la registrazione su Transifex, è possibile accedere alle traduzioni di tutti i progetti Odoo attraverso la [pagina principale](https://www.transifex.com/organization/odoo).

Collegamenti alle traduzioni correnti di Odoo:

* [versione 12.0](https://www.transifex.com/projects/p/odoo-12/)
* [versione 11.0](https://www.transifex.com/projects/p/odoo-11/)
* [versione 10](https://www.transifex.com/projects/p/odoo-10/)
* [versione di sviluppo](https://www.transifex.com/projects/p/odoo-master/)
* [documentazione 12.0](https://www.transifex.com/projects/p/odoo-12-doc/)
* [documentazione 11.0](https://www.transifex.com/projects/p/odoo-11-doc/)
* [documentazione 10.0](https://www.transifex.com/projects/p/odoo-10-doc/)

![](https://user-images.githubusercontent.com/564822/44791066-19754400-aba1-11e8-91cc-f97fc86f74b8.png)

## Team di traduzione su Transifex
Ogni lingua è gestita da un team di traduzione dedicato. All'interno di ciascun team, i membri possono avere ruoli differenti.

Traduttore: can submit translation suggestions (this is your role when you initially join a team)
Revisore: can approve translation suggestions from Translators
Coordinatore: can manage the members of the team and appoint Reviewers
Translators submit translation suggestions for any language and need the validation of reviewers before their translations are used in Odoo.

## Come scoprire da dove proviene un termine che si trova in Odoo?
Installare il modulo di nome «Integrazione Transifex" nel database Odoo. Verrà aggiunta una colonna Transifex nella vista ad albero delle traduzioni.

![](https://user-images.githubusercontent.com/564822/44792359-0617a800-aba4-11e8-9248-03cca2c894e8.png)

Se non è possibile trovare un particolare termine di una vista (es. un'etichetta), usare l'azione "Traduzione tecnica" dalla vista nella quale è presente il termine. Questo permette di accedere all'elenco delle traduzioni a partire dai campi visualizzati.

![](https://user-images.githubusercontent.com/564822/44791653-64438b80-aba2-11e8-8d7b-953ff2058f9b.png)

