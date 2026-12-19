# RFC-2026-04 Migrazione del Core Pay

<!-- hqai-4d8bbd860f24 -->

## Obiettivo
Riscrivere in Rust il payment-ingestion-service, oggi in Node.js/Fastify, senza cambiare contratti API e gRPC né lo schema PostgreSQL. Si punta a p99 sotto 15 ms e a circa il 70% di pod in meno, con rollout graduale e reversibile.

## Approccio
- Si parte dal PoC dell'endpoint di autorizzazione e si estende il servizio dopo un inventario completo.
- Stack: tokio, axum, sqlx con query verificate a compile-time, fred, rdkafka, tracing/OpenTelemetry verso Datadog.
- Il rollout usa lo Strangler Fig su Kong: shadow, canary, cutover, standby di 14 giorni, dismissione.
- La parità funzionale si dimostra con contract test e confronto delle risposte tra le due implementazioni.

## Ordine di lavoro
1. Analisi (0), da cui dipende la stima del ticket 7.
2. Setup e CI/CD (1, 2) e contratti (3).
3. Persistenza, Redis e Kafka (4, 5), poi endpoint di autorizzazione (6) e restanti (7).
4. Middleware, osservabilità e manifest (8, 9, 10).
5. Test di parità e di carico (11, 12).
6. Configurazione di Kong e rollback (13).
7. Rollout: shadow (14), canary (15), cutover e standby (16), dismissione (17).
8. La formazione (18) prosegue in parallelo per tutto il progetto.

Durante lo shadow e lo standby l'impegno attivo è basso: la durata di calendario è maggiore dei giorni stimati.

## Punti aperti
- Perimetro oltre l'endpoint di autorizzazione: la stima di 7,2 giorni è provvisoria e va rivista dopo l'analisi.
- Come neutralizzare gli effetti collaterali in shadow (scritture su DB, Kafka, provider di pagamento).
- Finestre di congelamento dei rilasci e picchi di fine anno che vincolano le date.
- Requisiti di conformità (PCI-DSS, audit): non inclusi nella stima.
- Copertura di test del servizio attuale come riferimento di parità.
- Soglie di rollback: oltre allo 0,05% di 5xx, servono soglie su latenza e correttezza?
- Disponibilità degli sviluppatori a tempo pieno e dei due esperti di Rust per formazione e revisione.
- Il passo al 100% non è osservato su carico reale prima del cutover: serve un piano di rollback pronto.

## Passi

- **1. Analisi del servizio esistente** (da assegnare, dal 21/12/2026 al 29/12/2026): Fare l'inventario completo del payment-ingestion-service v2.14.0: endpoint, contratti API/gRPC, query SQL, uso di Redis e Kafka, configurazioni e comportamenti non documentati. Definire il perimetro della migrazione e i criteri di parità, compresa la soglia di rollback. Verificare la copertura di test esistente come riferimento. Il ticket è chiuso quando l'elenco è approvato dal team e il ticket 7 può essere stimato con dati reali.
- **2. Setup progetto e linee guida Rust** (da assegnare, dal 29/12/2026 al 31/12/2026): Creare il workspace Rust con struttura dei moduli, configurazione di clippy e rustfmt, gestione di configurazione ed errori, e consolidare il codice del PoC. Scrivere le linee guida interne di codifica. Il ticket è chiuso quando il workspace compila senza warning, clippy e rustfmt passano e le linee guida sono pubblicate nella documentazione.
- **3. Pipeline CI/CD Rust** (da assegnare, dal 31/12/2026 al 08/01/2027): Realizzare la pipeline CI/CD con build Docker basata su cargo-chef, runner dedicati da 16 core, test, clippy, audit delle dipendenze e pubblicazione delle immagini. Verificare i tempi di build con cache calda. Il ticket è chiuso quando un merge sul ramo principale produce e pubblica un'immagine dopo il superamento di tutti i controlli.
- **4. Modelli dati e contratti API** (da assegnare, dal 31/12/2026 al 11/01/2027): Definire i tipi serde e prost per JSON e gRPC, con validazione degli input e mappatura degli errori identica al servizio attuale. Scrivere test di compatibilità contro i contratti esistenti. Il ticket è chiuso quando i test confermano che richieste e risposte sono equivalenti a quelle del servizio Node.js.
- **5. Strato di persistenza con sqlx** (da assegnare, dal 11/01/2027 al 18/01/2027): Implementare l'accesso a PostgreSQL 16 con sqlx, query verificate a compile-time, gestione di pool e transazioni e migrazioni, senza modificare lo schema. Scrivere test su un database reale. Il ticket è chiuso quando tutte le query inventariate sono coperte e i test passano in CI.
- **6. Integrazione Redis e Kafka** (da assegnare, dal 11/01/2027 al 18/01/2027): Integrare la cache Redis con fred e il producer Kafka con rdkafka, con consegna affidabile, retry e idempotenza. Prevedere un modo per disattivare scritture e pubblicazioni, necessario per lo shadow mode. Il ticket è chiuso quando i test di integrazione verificano consegna, retry e assenza di duplicati.
- **7. Endpoint di autorizzazione in produzione** (da assegnare, dal 18/01/2027 al 27/01/2027): Portare il PoC di POST /v1/transactions/authorize a livello produttivo: logica di business, idempotenza, timeout, gestione degli errori e graceful shutdown, usando persistenza, cache e Kafka reali. Il ticket è chiuso quando l'endpoint supera i test di parità sui casi principali e si arresta senza perdere richieste in corso.
- **8. Endpoint e logica restanti** (da assegnare, dal 18/01/2027 al 02/02/2027): Migrare gli altri endpoint, consumer e job emersi dall'inventario. La stima di 7,2 giorni è provvisoria: va rivista subito dopo il ticket 0 e comunicata al team. Il ticket è chiuso quando ogni elemento del perimetro approvato è migrato e coperto dai test di parità.
- **9. Middleware tower e sicurezza** (da assegnare, dal 11/01/2027 al 14/01/2027): Implementare con tower rate limiting, autenticazione, health check, metriche, limiti di payload e le altre protezioni oggi presenti nel servizio Node.js. Il ticket è chiuso quando ogni protezione dell'inventario ha un equivalente testato e gli health check sono utilizzabili dalle probe Kubernetes.
- **10. Osservabilità Datadog** (da assegnare, dal 14/01/2027 al 20/01/2027): Configurare tracing e OpenTelemetry OTLP verso Datadog, metriche, dashboard e allarmi, garantendo parità dei log con il servizio legacy. Il ticket è chiuso quando i dati arrivano su Datadog da un ambiente di test, le dashboard mostrano latenza ed errori e gli allarmi sono attivi.
- **11. Manifest Kubernetes e dimensionamento** (da assegnare, dal 20/01/2027 al 22/01/2027): Scrivere i manifest Helm per EKS con risorse, autoscaling, probe e configurazione dei segreti, dimensionando il servizio per ridurre i pod del 70% rispetto al legacy. Il ticket è chiuso quando il servizio si installa su un ambiente di prova, scala correttamente e il dimensionamento è documentato.
- **12. Test di parità funzionale** (da assegnare, dal 02/02/2027 al 10/02/2027): Costruire la suite di contract test e il confronto automatico delle risposte tra Node.js e Rust su casi di autorizzazione, errori e casi limite. Il ticket è chiuso quando tutte le differenze sono corrette o accettate per iscritto e la suite gira in CI.
- **13. Test di carico e tail latency** (da assegnare, dal 27/01/2027 al 02/02/2027): Eseguire test k6 sul servizio completo con database, Redis e Kafka reali. Verificare p99 sotto 15 ms, analizzare memoria e CPU e stimare pod e costi. Il ticket è chiuso quando il report conferma l'obiettivo o indica le correzioni necessarie.
- **14. Configurazione Kong e rollback automatico** (da assegnare, dal 22/01/2027 al 28/01/2027): Configurare su Kong il mirroring del traffico, il routing pesato per il canary e la regola di rollback automatico oltre lo 0,05% di 5xx. Valutare con il team se servano anche soglie su latenza e correttezza. Il ticket è chiuso quando il rollback è provato in un ambiente di prova e scatta in modo automatico.
- **15. Fase 1: shadow traffic** (da assegnare, dal 10/02/2027 al 16/02/2027): Distribuire in produzione in modalità shadow, con il 100% del traffico duplicato per 2 settimane, dopo aver verificato che scritture su DB, messaggi Kafka e chiamate ai provider siano neutralizzati. Controllare stabilità, memory leak e parità dei log. Il ticket è chiuso quando le 2 settimane trascorrono senza anomalie aperte e senza effetti collaterali.
- **16. Fase 2: canary release** (da assegnare, dal 28/01/2027 al 03/02/2027): Eseguire il canary con passi 1%, 5%, 25% e 50% in circa 2 settimane, con monitoraggio e analisi delle anomalie a ogni passo. Verificare prima che non ricadano in un congelamento dei rilasci. Il ticket è chiuso quando il 50% è stabile e ogni anomalia è analizzata e risolta.
- **17. Fase 3: cutover e standby** (da assegnare, dal 02/02/2027 al 05/02/2027): Portare il traffico al 100%, scalare Node.js a zero e monitorare per i 14 giorni di standby, con possibilità di rollback. Scrivere il runbook operativo. Il ticket è chiuso quando lo standby finisce senza incidenti e il runbook è approvato.
- **18. Dismissione del servizio legacy** (da assegnare, dal 03/02/2027 al 05/02/2027): Archiviare il repository Node.js, rimuovere le risorse inutilizzate, aggiornare la documentazione e verificare i costi. Il ticket è chiuso quando non restano risorse legacy attive e il risparmio è confermato.
- **19. Formazione e pair programming** (da assegnare, dal 05/02/2027 al 12/02/2027): Organizzare sessioni settimanali di pair programming e revisione del codice, con tempo dedicato dei due sviluppatori esperti di Rust. Concordare in anticipo la loro disponibilità. Il ticket è chiuso quando le sessioni si sono tenute per tutta la durata del progetto e il resto del team ha rivisto o scritto codice Rust.

---

*powered by HQ-80*
