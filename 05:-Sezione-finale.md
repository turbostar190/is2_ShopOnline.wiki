## Diagramma infrastrutturale del deploy finale, CI/CD, stack tecnologico utilizzato

L'infrastruttura tecnologica relativa a questo progetto è così composta:
- il client opera sul frontend dell'applicativo, interagendo con l'interfaccia grafica web funzionante su qualsiasi browser moderno;
- l'interfaccia grafica comunica con l'intera infrastruttura di backend: nel dettaglio, il frontend comunica direttamente al server web NodeJS, il quale a sua volta fa da tramite con il database persistente remoto MongoDB.

Il frontend e il backend comunicano tra di loro attraverso richieste HTTP. Le API Restful restituiscono la risposta in formato JSON. NodeJS con il framework ExpressJS permette di definire in maniera rapida ed efficace route specifiche per ogni tipo di richiesta e di azione. È così che sono state implementate le API, mantenendo saldi gli standard RestFul definiti riguardo ai codici di stato e ai parametri di ritorno.  
Le API sono state testate innanzitutto utilizzando l'applicativo Postman, successivamente utilizzando l'interfaccia Swagger di OpenAPI.  
Il database comunica con backend Node attraversa una libreria specifica denominata _mongoose_. La comunicazione al database non avviene mai direttamente da frontend.

Il deploy finale avviene sull'infrastruttura Heroku tramite una Github Actions, avviata automaticamente ad ogni _push_ oppure _pull request_ sulla branch `master`. Vengono prima eseguiti i test e solo successivamente, se non sono riportati errori, il _job_ di _release_ completa l'aggiornamento remoto. In meno di un paio di minuti si ha quindi la verifica del lavoro svolto sui test pre-definiti e la nuova versione online.

![Infrastruttura](https://user-images.githubusercontent.com/66215169/172448269-9a2a9997-8024-4e0d-8c7c-243a6a4badd6.jpeg)

## Conclusioni

Il team è rimasto sorpreso dalle nuove tecnologie portate a conoscenza da questo corso, che sicuramente verranno applicate dapprima in ambito personale e successivamente proposte, se non già previste, in ambito lavorativo.
