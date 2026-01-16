## Linee guida gestione versioni

> [!IMPORTANT]
> ~~Dato che la frequenza annuale dei rilasci di Odoo implica un notevole sforzo tecnico di porting dei moduli della localizzazione, il PSC OCA Italia ha deciso di supportare solo le ultime due versioni pari.~~
>
> ~~Questo implica che le PR su versioni con minore priorità potranno essere fatte ma riceveranno meno amore.~~
>
> Dalla 19 vengono supportate anche le dispari

### Apertura issue

Per facilitare la tracciatura delle correzioni/migliorie sulle versioni supportate aprire una issue aggiungendo la descrizione, tramite use case, del problema o della nuova funzionalità.

Il modello da usare per la issue è il seguente:

``` 
[eventuale descrizione ulteriore al titolo]
**Versioni affette**:
 - [ ] v14: [riferimento alla PR con # seguito dal numero]
 - [ ] v16: [come sopra]
```

### Chiusura issue

La issue verrà chiusa quando tutte le versioni supportate saranno aggiornate.  

Se una issue è inattiva per diversi mesi viene automaticamente etichettata come **stale** e successivamente chiusa.

Per maggiori informazioni sul team sviluppo: https://www.odoo-italia.org/contribuire/sviluppo