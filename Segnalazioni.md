Questa pagina serve a tenere traccia di alcune problematiche riscontrate nelle stringhe sorgente di Odoo.   

Viene prima mostrato il problema e poi viene spiegato come è stato risolto.

## Modulo _account_

### Versione 11.0

#### Problema

Nella versione 10.0 è presente una voce di menù chiamata *Accounting* → *Contabilità* che contiene sia la parte di fatturazione che la parte di contabilità vera e propria.

![Odoo v.10.0](https://ibin.co/4Jzc0qH2tULk.png)    


Nella versione 11.0 Odoo ha "nascosto" le funzionalità di base della contabilità e nel contempo ha modificato la voce di menù da *Accounting* in *Invoicing* → *Fatturazione*.

![Odoo v.11.0](https://ibin.co/4Jze2yiAzvew.png)

Questo comporta che quando viene attivata la contabilità, dentro quel menù vengono inserita tutta la parte contabile e la voce di menù risulta quindi errata.   

***

#### Risoluzione

È stata forzata la traduzione di *Invoicing* con *Contabilità*.

https://www.transifex.com/odoo/odoo-11/translate/#it/account/119288010?q=text%3Ainvoicing


### Versione 10.0 - 11.0

#### Problema

In entrambe le versioni è presente una sottovoce del menù *Contabilità* chiamata erroneamente *Adviser*, che significa *Consulente*.

![Odoo v.10.0](https://ibin.co/4Jzhp8qngC8f.png)

![Odoo v.11.0](https://ibin.co/4Jzi2ZDwg0yH.png)


***


#### Risoluzione

È stata forzata la traduzione di *Adviser* con *Operazioni contabili*.

https://www.transifex.com/odoo/odoo-10/translate/#it/account/96742700?q=text%3AAdviser

https://www.transifex.com/odoo/odoo-11/translate/#it/account/119288766?q=text%3Aadviser

