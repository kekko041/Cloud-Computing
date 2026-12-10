# Approfondimento — L'Ecosistema Apache per Big Data e Dati IoT

*Integrazione alle Materie 3 ([`03_database_data_analysis_bigdata.md`](03_database_data_analysis_bigdata.md)) e 6 ([`06_machine_learning_iot_ia.md`](06_machine_learning_iot_ia.md)) per il concorso MIT-EPI, calibrata sul taglio dell'orale (Prof. Pinna su correttezza/concorrenza, Ing. Lazzaretti su filiera dati/statistica, approccio Security-by-Design).*

---

## 1. Perché esiste un intero ecosistema Apache per Big Data e IoT

Un sistema IoT su scala nazionale (es. sensori strutturali su ponti e viadotti, varchi traffico autostradale, rilevatori ferroviari, boe/AIS marittimi) rompe i limiti di un database tradizionale lungo tutte le **"V" del Big Data**:
* **Volume:** milioni di letture al minuto accumulate su anni di serie storiche.
* **Velocity:** flussi continui *event-driven* che richiedono reazione in millisecondi/secondi (es. allarme anomalia vibrazionale).
* **Variety:** telemetria binaria/JSON dai sensori, log di rete, immagini/video da droni e telecamere, dati tabellari amministrativi.
* **Veracity:** sensori fuori taratura, pacchetti duplicati, dati che arrivano **fuori ordine** o **in ritardo** per perdita temporanea di connettività 4G/5G in galleria.

Nessun singolo software risolve tutto: l'ecosistema **Apache** separa nettamente le responsabilità in una pipeline a strati disaccoppiati.

```mermaid
flowchart LR
    subgraph EDGE ["1. Campo & Edge IoT"]
        S["Sensori<br/>(Ponti, Strade, Ferrovie)"] -->|MQTT / CoAP / OPC-UA| GW["Edge Gateway<br/>(Apache MiNiFi / Mosquitto)"]
        GW -->|"mTLS + Buffering locale"| NIFI["Apache NiFi /<br/>Kafka Connect"]
    end

    subgraph STREAM ["2. Backbone & Stream Processing"]
        NIFI --> K["Apache Kafka<br/>(Topic partizionati)"]
        K -->|Eventi real-time| FLINK["Apache Flink /<br/>Spark Streaming"]
        FLINK -->|Allarmi immediati| ALERT["Sistema Allerta<br/>(Human-in-the-loop)"]
    end

    subgraph STORAGE ["3. Storage & Lakehouse"]
        K -->|Scritture massive time-series| CASS["Apache Cassandra<br/>(NoSQL AP / Time-Series)"]
        FLINK -->|Micro-batch / Compaction| LAKE["Data Lakehouse<br/>(Apache Parquet + Iceberg<br/>su Object Storage PSN)"]
    end

    subgraph ANALYTICS ["4. Analytics, ML & Orchestrazione"]
        LAKE --> SPARK["Apache Spark<br/>(Batch, SQL, MLlib)"]
        K --> DRUID["Apache Druid<br/>(OLAP Real-time)"]
        DRUID --> BI["Apache Superset /<br/>Dashboard MIT"]
        SPARK --> BI
        AF["Apache Airflow<br/>(Orchestratore DAG)"] -.->|Schedula pipeline| SPARK
    end
```

---

## 2. I Mattoni Principali: Cosa Fanno e Come Funzionano

### 2.1 Ingestione dall'Edge: Protocolli IoT, Apache NiFi e Kafka Connect
I sensori sul campo **non parlano direttamente** il protocollo nativo di Kafka: hanno poca CPU, poca batteria e reti instabili, quindi usano **MQTT** (publish/subscribe su TCP), **CoAP** (REST leggero su UDP) o protocolli industriali OT (**Modbus**, **OPC-UA**).
* **Ruolo del bridge / Edge Gateway:** raccoglie i messaggi MQTT/CoAP, li aggrega o filtra localmente (*Edge Computing*) e li inoltra verso il data center/cloud.
* **Apache NiFi (e la versione leggera per Edge, Apache MiNiFi):** è uno strumento di **dataflow automation** basato su *Flow-Based Programming*:
  * Gestisce nativamente **backpressure** (se Kafka o la rete rallentano, NiFi mette in coda senza far esplodere la memoria) e **buffering su disco** sull'Edge.
  * Converte formati (es. CSV/JSON rumorosi → **Apache Avro** o **Parquet** con schema validato).
  * Mantiene la **Data Provenance** (tracciabilità di ogni pacchetto dall'origine alla destinazione).
* **Kafka Connect:** alternativa leggera e dichiarativa per collegare sorgenti e destinazioni standard a Kafka tramite *Source Connector* (es. MQTT, CDC da PostgreSQL tramite Debezium) e *Sink Connector* (es. verso S3/Iceberg, Cassandra o Elasticsearch).

---

### 2.2 Backbone di Streaming: Apache Kafka
**Definizione netta:** Kafka è un **log distribuito, persistente, partizionato e replicato** di eventi (*append-only commit log*), non una semplice coda effimera (a differenza di un broker classico come RabbitMQ, Kafka **non cancella** il messaggio appena viene letto, ma lo conserva per un periodo di *retention* configurabile).

#### Meccanismo interno (molto apprezzato all'orale)
* **Topic e Partizioni:** ogni flusso logico (es. `mit.sensori.viadotti`) è un **Topic**, suddiviso fisicamente in più **Partizioni** distribuite su più **Broker** (con replica per tolleranza ai guasti; nei cluster moderni il coordinamento usa **KRaft**, che ha sostituito Apache ZooKeeper).
* **Chiave di partizionamento e ordinamento:** se il producer imposta come chiave `id_viadotto`, Kafka garantisce che tutti gli eventi di quel viadotto finiscano nella **stessa partizione**, mantenendone **l'ordine temporale stretto** all'interno della partizione (non esiste invece un ordinamento globale tra partizioni diverse).
* **Consumer Group e Offset:** più istanze di un servizio formano un *Consumer Group*; ogni partizione è assegnata a **un solo consumer** del gruppo (scalabilità orizzontale legata al numero di partizioni). Ogni consumer memorizza l'**offset** (posizione letta): se un servizio crasha o se cambia l'algoritmo di analisi, si può fare **replay** ripartendo da un offset precedente.

#### Garanzie di consegna (taglio formale Prof. Pinna)
| Semantica | Come si ottiene | Trade-off |
|---|---|---|
| **At-most-once** | Il consumer aggiorna l'offset *prima* di elaborare | Massima velocità, possibile perdita dati in caso di crash |
| **At-least-once** | Commit offset *dopo* l'elaborazione + retry producer (`acks=all`) | Nessuna perdita, ma possibili **duplicati** → il consumer deve essere **idempotente** |
| **Exactly-once (EOS)** | *Idempotent Producer* + *Transactional API* (Kafka→Kafka) | Massima correttezza su aggregazioni/contatori, maggiore latenza e complessità |

---

### 2.3 Elaborazione Distribuita: MapReduce vs Apache Spark vs Apache Flink

| Motore | Modello di esecuzione | Latenza tipica | Punto di forza | Quando usarlo (MIT) |
|---|---|---|---|---|
| **Hadoop MapReduce** | Batch puro su disco (**HDFS** tra fase Map e Reduce) | Minuti / Ore | Semplicità storica su terabyte statici | Ormai superato per carichi iterativi e streaming |
| **Apache Spark** | **In-memory DAG engine** (batch + **Structured Streaming** a micro-batch) | Secondi (micro-batch) / Minuti (batch) | Unifica SQL, ETL, Graph e **MLlib** | Addestramento modelli ML, ETL pesanti su Data Lake, reportistica PNRR |
| **Apache Flink** | **True Streaming** nativo (evento per evento) | Millisecondi | **Event-Time**, **Watermark**, stato distribuito con checkpoint | Rilevamento anomalie IoT in tempo reale, gestione ritardi di rete, CEP |

#### Perché nell'IoT si parla di Event Time e Watermark (Concetto chiave di Flink/Spark Streaming)
I sensori su autostrade o ferrovie possono perdere segnale e inviare misure con 10 minuti di ritardo:
* **Processing Time:** l'istante in cui il server cloud *riceve* l'evento. Usarlo per aggregazioni su finestre temporali ("media vibrazioni tra 10:00 e 10:05") produce dati **sbagliati** se i pacchetti arrivano in ritardo.
* **Event Time:** il timestamp in cui il sensore ha *misurato* l'evento.
* **Watermark:** marcatore temporale logico che dichiara *"non mi aspetto più eventi con Event Time precedente a $T$ (salvo gestire ritardi estremi con side output)"*, permettendo di chiudere le finestre temporali in modo **matematicamente consistente** anche con reti instabili.
* **Fault Tolerance in Flink:** usa snapshot asincroni distribuiti (**algoritmo di Chandy-Lamport** con *checkpoint barrier* iniettate nello stream) per ripristinare esattamente lo stato consistente dopo un guasto di un nodo.

---

### 2.4 Storage per Big Data e IoT: HDFS, Parquet, Iceberg, Cassandra

Nell'IoT il problema è duplice: **scrivere velocemente** milioni di punti temporali e **leggere velocemente** grandi finestre storiche per BI e Machine Learning.

1. **Apache HDFS vs Object Storage Cloud (es. S3 / PSN):**
   * **HDFS** divide i file in grandi blocchi (tipicamente **128 MB**), li replica su più nodi (fattore di replica default **3x**) e sposta il calcolo vicino ai dati (*data locality*).
   * Nel Cloud moderno (es. PSN), al posto di HDFS si usa quasi sempre **Object Storage S3-compatibile** (disaccoppia storage e compute, costa meno, abilita *Object Lock* immutabile contro ransomware).
2. **Formati file colonnari — Apache Parquet (e ORC) vs JSON/CSV/Avro:**
   * **Avro (orientato alle righe):** ideale in **Kafka** per serializzare singoli eventi in transito (compatto, schema evolutivo tramite *Schema Registry*).
   * **Parquet (orientato alle colonne):** ideale su **Data Lake** per analisi. Se una tabella ha 80 colonne di telemetria ma una query legge solo `timestamp` e `accelerazione_z`, Parquet legge **solo quelle 2 colonne** (*column pruning*) e salta interi blocchi grazie alle statistiche min/max (*predicate pushdown*), con altissima compressione per dati omogenei.
   * **Apache Arrow:** formato colonnare **in-memory** condiviso tra Spark, Python/Pandas, DuckDB e Flink per scambiare dati tra motori senza serializzazione (*zero-copy*).
3. **Apache Iceberg (e Apache Hudi / Delta Lake) — Il livello Data Lakehouse:**
   * I file Parquet puri su Object Storage non supportano `UPDATE`/`DELETE` transazionali né lettura coerente durante scritture concorrenti.
   * **Apache Iceberg** aggiunge uno strato di metadati (snapshot) sopra Parquet rendendo il Data Lake **ACID**: supporta transazioni concorrenti, **Time Travel** (interrogare lo stato dei dati a ieri per riprodurre un addestramento ML!) e **Schema Evolution** senza riscrivere terabyte di file.
4. **Apache Cassandra (e Apache HBase) — NoSQL Wide-Column per Time-Series IoT:**
   * **Architettura:** *masterless peer-to-peer* a ring (*consistent hashing*), nessun *Single Point of Failure*.
   * **CAP:** sistema **AP** con consistenza configurabile (*tunable consistency*, es. `QUORUM` in lettura/scrittura: $R + W > N$).
   * **Perché è ottimo per IoT:** usa *LSM-Tree (Log-Structured Merge-tree)* + *memtable/SSTable*, quindi le scritture sono sequenziali e **velocissime**.
   * **Attenzione modellazione (domanda tipica da ingegnere!):** in Cassandra si modella sulle query (*query-driven*). Per evitare che un sensore che scrive per anni crei una partizione gigante (*unbounded partition*), si fa **bucketing temporale** nella partition key: `PRIMARY KEY ((id_sensore, giorno), timestamp)`.

---

### 2.5 Orchestrazione e Analisi OLAP Real-Time: Airflow, Druid, Superset

* **Apache Airflow:** **non elabora i dati**, ma **orchestra** i workflow batch/ML come **DAG (Directed Acyclic Graph)** scritti in Python (*Pipeline as Code*). Esempio: alle 02:00 lancia ingestione → controllo qualità → job **Spark** → ri-addestramento modello → notifica esito. Garantisce gestione dipendenze, *retry* automatici e tracciabilità (*backfill*).
* **Apache Druid:** datastore analitico distribuito ottimizzato per **serie storiche e query OLAP sub-secondo** ad alta concorrenza. Si collega direttamente a **Kafka** per indicizzare eventi in tempo reale e servire dashboard interattive (es. **Apache Superset**) sul traffico autostradale in tempo reale.
* **Apache Atlas / Apache Ranger:** governance del Data Lake — rispettivamente **Data Lineage / Catalogo metadati** (Atlas) e **controllo accessi granulare RBAC/ABAC + audit** (Ranger).

---

## 3. Architettura Lambda vs Architettura Kappa (Confronto da Orale)

Quando la commissione chiede: *"Come combiniamo l'analisi storica accurata con il monitoraggio in tempo reale dei sensori?"*

```mermaid
flowchart TB
    subgraph LAMBDA ["Architettura Lambda (2 rami paralleli)"]
        direction LR
        S1[Eventi IoT / Kafka] --> SP[Speed Layer<br/>Flink/Spark Streaming]
        S1 --> BL[Batch Layer<br/>HDFS/Parquet + Spark Batch]
        SP --> SV[Serving Layer / Query]
        BL --> SV
    end

    subgraph KAPPA ["Architettura Kappa (1 solo ramo streaming)"]
        direction LR
        S2[Eventi IoT] --> K2[Apache Kafka<br/>Log immutabile + Retention estesa]
        K2 --> F2[Apache Flink<br/>Unica logica streaming]
        F2 --> DB2[Serving DB / Lakehouse Iceberg]
    end
```

* **Lambda Architecture:** separa **Batch Layer** (fonte di verità immutabile, ricalcolo completo ma alta latenza) e **Speed Layer** (bassa latenza ma approssimato).
  * *Trade-off:* massima robustezza al ricalcolo storico, ma **duplicazione del codice** (devi scrivere e mantenere la stessa business logic due volte su due framework diversi!).
* **Kappa Architecture:** elimina il ramo batch separato. Tutto passa per un log append-only (**Kafka**) con retention lunga (o tiered storage) ed è elaborato da **un unico motore streaming** (es. **Flink**). Se cambia la logica di calcolo, si lancia una nuova versione del job che **rilegge i dati storici dal topic Kafka** (replay).
  * *Trade-off:* un solo codebase da mantenere, ma richiede una gestione attenta dello stato e del *replay* su grandi volumi storici.

---

## 4. Sicurezza, Privacy e Normativa PA su Pipeline Apache Big Data & IoT

Per distinguersi in un concorso MIT/PA, ogni architettura Apache va chiusa con i vincoli di sicurezza e legge:

1. **Sicurezza Edge → Cloud (Zero Trust & NIS2):**
   * I sensori su ponti/ferrovie sono in ambienti fisicamente esposti (*OT — Operational Technology*): separazione tra rete OT e rete IT aziendale tramite DMZ/firewall industriali.
   * Autenticazione forte dei gateway con **mTLS (Mutual TLS 1.3)** e certificati X.509 per evitare *sensor spoofing* o *data poisoning*.
   * Su Kafka: cifratura in transito (**TLS**), autenticazione (**mTLS / SASL-SCRAM / OAuth2**), autorizzazione per topic (**ACL** secondo il principio del minimo privilegio).
   * Cifratura *at-rest* (AES-256) su Object Storage/HDFS/Cassandra con gestione chiavi su **KMS/HSM** su **Polo Strategico Nazionale (PSN)**.
2. **GDPR e Dati Personali nell'IoT:**
   * Attenzione: molti dati IoT della mobilità sono **dati personali** (targhe lette da telecamere ANPR, telepedaggio, indirizzi MAC/Wi-Fi, geolocalizzazione veicoli).
   * Applicare **Privacy by Design (art. 25 GDPR)**: **filtraggio, anonimizzazione o pseudonimizzazione già sull'Edge** (es. inviare verso Kafka solo conteggi aggregati o targhe pseudonimizzate con hash rotante), minimizzazione e **DPIA obbligatoria (art. 35 GDPR)** per monitoraggio sistematico su larga scala.
3. **AI Act & Governance Dati:**
   * Se il flusso `Kafka → Flink → Modello ML` genera allerte su cedimenti strutturali o blocchi della circolazione ferroviaria, il sistema ricade nell'**alto rischio AI Act**: servono **Data Lineage** (es. Iceberg Time Travel + Atlas + NiFi Provenance) per dimostrare *su quali esatti dati* è stato addestrato il modello, log immodificabili e **supervisione umana obbligatoria (Human-in-the-loop)**.

---

## 5. Tabella Sinottica Rapida per l'Orale ("Cosa scelgo e perché?")

| Bisogno nel progetto MIT | Tecnologia Apache corretta | Alternativa sbagliata da evitare |
|---|---|---|
| Raccogliere dati eterogenei da gateway IoT con backpressure e routing visivo | **Apache NiFi / MiNiFi** | Scrivere script cron fragili senza buffering |
| Disaccoppiare produttori e consumatori con replay e partizioni ordinate | **Apache Kafka** | Inserire migliaia di eventi/sec direttamente in PostgreSQL |
| Analisi continua con finestre temporali event-time e latenza millisecondi | **Apache Flink** | Hadoop MapReduce (solo batch su disco) |
| Elaborazione batch su terabyte storici + addestramento ML distribuito | **Apache Spark (SQL / MLlib)** | Elaborare tutto in memoria su un singolo server Python/Pandas |
| Scritture IoT ad altissima frequenza, masterless, alta disponibilità (AP) | **Apache Cassandra** | Un RDBMS single-node per terabyte di serie storiche grezze |
| Salvare dati analitici sul Data Lake risparmiando I/O e spazio | **Apache Parquet** + **Apache Iceberg** | Lasciare terabyte di file JSON/CSV grezzi senza table format |
| Interrogazioni OLAP sub-secondo in tempo reale per dashboard traffico | **Apache Druid** (+ **Superset**) | Eseguire `SELECT GROUP BY` pesanti direttamente su HDFS grezzo |
| Schedulare e monitorare dipendenze tra job batch notturni (DAG) | **Apache Airflow** | Usare Airflow per spostare/trasformare gigabyte di dati direttamente |

---

## 6. Tre Domande Tipiche da Orale (con Traccia di Risposta da 30/30)

1. **«Come progetterebbe la pipeline dati per i sensori IoT sui viadotti del MIT utilizzando tecnologie Apache?»**
   * *Traccia:* Sensori (MQTT) → Edge Gateway con buffering locale e pre-aggregazione (MiNiFi) → **mTLS** → **Apache Kafka** (partizionato per `id_viadotto` per preservare l'ordine cronologico dei singoli ponti) → doppio ramo/Kappa: **Apache Flink** per *event-time anomaly detection* con watermark (allerta operatore umano, AI Act) + **Kafka Connect/Flink** verso Data Lakehouse (**Parquet + Apache Iceberg** su PSN) per analisi storiche con **Spark** e dashboard su **Druid/Superset** orchestrate da **Airflow**.
2. **«Perché usare Apache Kafka invece di scrivere direttamente i dati dei sensori dentro un database relazionale o un Data Lake?»**
   * *Traccia:* **Disaccoppiamento temporale e di carico** (picchi di traffico IoT assorbiti dal log distribuito senza mandare in saturazione il DB), **multi-consumatore** (lo stesso flusso alimenta contemporaneamente allarmi real-time, archivio storico e monitoring senza replicare l'ingestione), **ordinamento per partizione** e **replay** tramite offset. Trade-off: introduce complessità operativa e richiede gestione attenta della semantica di consegna (*at-least-once* + consumer idempotenti o *exactly-once*).
3. **«Qual è la differenza tra Apache Spark e Apache Flink, e tra Apache Parquet e Apache Iceberg?»**
   * *Traccia:* Spark nasce come motore batch in-memory (con estensione micro-batch Structured Streaming) fortissimo su ETL/SQL/MLlib; Flink è *true streaming* nativo pensato per latenze di millisecondi e gestione rigorosa di *event-time*/stato (checkpoint Chandy-Lamport). Parquet è il **formato fisico colonnare** del singolo file; Iceberg è il **table format** che coordina migliaia di file Parquet offrendo garanzie **ACID**, snapshot e *time travel* sul Data Lake.
