# Simulazione Orale #7: Database per Dati da Sensori, Teorema CAP, Backup e Continuità

*Domanda di approfondimento (M03 Database/big data, M04 Amministrazione DB e sistemi operativi, M12 NIS) — segue la [Simulazione #6](06_ml_anomaly_detection_ponti.md). Sessione di simulazione interattiva dell'11/12/2026.*

## 📝 Domanda della Commissione
> *"I dati di questi sensori vanno conservati per anni. Che tipo di database userebbe: relazionale, NoSQL o time-series? Come si colloca la scelta rispetto al teorema CAP, e come garantirebbe backup e continuità del servizio?"*

---

## 🗣️ Risposta data in simulazione
> *Nessuna risposta fornita: domanda studiata direttamente sulla risposta modello.*

## 📊 Valutazione: non assegnata
Da riprovare a voce dopo lo studio: esporre in 3-4 minuti le tre parti (scelta del database → CAP → backup e continuità).

### 💡 Come attaccare la domanda se ci si blocca
Partire dalla forma del dato: *"Sono misure con un timestamp, scritte di continuo e mai modificate, interrogate per intervalli di tempo → è il caso d'uso di un database time-series → ma l'anagrafica di ponti e sensori ha relazioni e serve integrità → relazionale → quindi più database, ognuno per il suo dato…"*.

---

## 🏆 La Risposta da 28-30

### 1. Quale database? → Persistenza poliglotta
Non esiste un database giusto per tutto: si sceglie **in base alla forma del dato e al modo in cui viene interrogato**.

**Prima, una stima dei volumi (impressiona la commissione):**
500 ponti × ~20 sensori × 100 campioni al secondo = **~1 milione di punti al secondo** di dato grezzo, cioè decine di miliardi al giorno. Per questo il grezzo si riduce già all'edge (vedi [Simulazione #5](05_iot_monitoraggio_strutturale_ponti.md)) e al centro arrivano soprattutto indicatori aggregati.

| Dato | Caratteristiche | Database | Perché |
|---|---|---|---|
| **Misure dei sensori** | Con timestamp, scritte di continuo (*append-only*), mai aggiornate, lette per intervalli di tempo e aggregate | **Time-series** (TimescaleDB, InfluxDB) | Alta velocità di scrittura, partizionamento per tempo, compressione (anche 90%+), aggregazioni continue, politiche di conservazione automatiche |
| **Anagrafica** (ponti, sensori, manutenzioni, allerte) | Relazioni tra entità, aggiornamenti, serve integrità | **Relazionale** (PostgreSQL) | Transazioni **ACID**, integrità referenziale, SQL |
| **Storico grezzo pluriennale** | Grandi volumi, letto raramente (analisi, riaddestramento dei modelli) | **Object storage / data lake** (formato colonnare Parquet) | Costo per GB minimo, scala senza limiti |

- **TimescaleDB** ha un vantaggio pratico: è un'estensione di PostgreSQL, quindi misure e anagrafica stanno nello stesso motore e si possono unire con una normale JOIN in SQL.
- **Alternativa NoSQL** per volumi ancora maggiori: un database *wide-column* come **Cassandra**, nato per scritture massive e distribuite.

**Ciclo di vita del dato (tiering):**
```mermaid
flowchart LR
  H["HOT<br/>ultimi giorni/settimane<br/>alta risoluzione, SSD"] --> W["WARM<br/>mesi<br/>dati aggregati (es. medie orarie)"]
  W --> C["COLD<br/>anni<br/>object storage compresso"]
```
Il **downsampling** (sostituire il grezzo con aggregati man mano che invecchia) e le **politiche di conservazione** tengono sotto controllo costi e prestazioni.

**Trade-off da nominare:** più database = ognuno ottimizzato per il suo dato, ma più complessità operativa, più competenze da avere in casa, più punti da proteggere e da includere nei backup.

### 2. Il teorema CAP

**Enunciato (con rigore, gradito al Presidente):** un sistema di dati **distribuito** non può garantire contemporaneamente tutte e tre le proprietà:
- **C** — *Consistency*: ogni lettura vede l'ultima scrittura (consistenza forte, *linearizzabilità*);
- **A** — *Availability*: ogni richiesta a un nodo funzionante riceve una risposta;
- **P** — *Partition tolerance*: il sistema continua a funzionare anche se la rete si divide e i nodi non comunicano.

Formulato da Brewer (2000), dimostrato da Gilbert e Lynch (2002).

**Il punto che fa la differenza:** in un sistema distribuito le partizioni di rete **capitano comunque**, quindi P non è una scelta. La vera scelta è: **quando c'è una partizione, rinuncio alla consistenza (AP) o alla disponibilità (CP)?** L'estensione **PACELC** aggiunge che anche senza partizioni c'è un compromesso tra **latenza e consistenza**.

**Applicato al nostro sistema: scelte diverse per dati diversi**

| Dato | Scelta | Motivo |
|---|---|---|
| **Ingestione delle misure** | **AP** (consistenza eventuale) | Meglio continuare ad accettare misure anche durante un guasto di rete: un dato in ritardo di qualche secondo è accettabile, perderlo no. Le misure non vanno in conflitto (ogni punto è identificato da sensore + timestamp), quindi le scritture sono **idempotenti** e si riconciliano facilmente |
| **Stato delle allerte, anagrafica, decisioni** (es. ponte chiuso) | **CP** (consistenza forte) | Tutti gli operatori devono vedere lo stesso stato: due centrali che vedono stati diversi dello stesso ponte sono un rischio per la sicurezza pubblica |

Collegamenti utili:
- **ACID** (relazionale, consistenza forte) vs **BASE** (*Basically Available, Soft state, Eventually consistent*, tipico del NoSQL).
- In Cassandra la consistenza è **regolabile** per singola operazione: con un fattore di replica N, scegliendo letture (R) e scritture (W) con **R + W > N** (es. QUORUM) si ottiene una lettura consistente.

### 3. Backup e continuità del servizio

**Primo concetto chiave: replica ≠ backup**
- La **replica** protegge dai guasti hardware e garantisce la disponibilità, ma **copia anche gli errori**: una cancellazione sbagliata o un ransomware si propagano subito su tutte le repliche.
- Il **backup** è una copia nel tempo che protegge da errori logici, cancellazioni e ransomware. Servono **entrambi**.

**Secondo concetto chiave: RPO e RTO**, definiti dalla *Business Impact Analysis* (BIA):
- **RPO** (*Recovery Point Objective*): quanti dati posso permettermi di perdere, espresso in tempo.
- **RTO** (*Recovery Time Objective*): in quanto tempo devo ripristinare il servizio.
- Per le **allerte** servono RPO e RTO molto bassi; per lo **storico** sono accettabili valori più alti. Più sono bassi, più la soluzione costa.

**Backup**
- Regola **3-2-1**: 3 copie, su 2 supporti diversi, 1 fuori sede. Versione moderna **3-2-1-1-0**: più 1 copia **immutabile o offline** (protezione dal ransomware, es. *object lock* in modalità WORM) e 0 errori al test di ripristino.
- Backup completi, incrementali e differenziali; per PostgreSQL il **ripristino a un istante preciso** (*Point-In-Time Recovery*) tramite l'archiviazione dei WAL.
- Backup **cifrati** e con credenziali separate da quelle di produzione: se un attaccante compromette la produzione, non deve poter cancellare anche i backup.
- **Test di ripristino periodici**: un backup mai ripristinato non è un backup.

**Continuità (alta affidabilità e disaster recovery)**
```mermaid
flowchart LR
  subgraph SitoA["Sito primario"]
    P[(DB primario)] -- "replica sincrona<br/>RPO = 0" --> S1[(Replica locale)]
  end
  subgraph SitoB["Sito DR (distanza geografica)"]
    S2[(Replica DR)]
  end
  P -- "replica asincrona<br/>RPO = secondi" --> S2
  P -. "backup immutabili" .-> B[(Object storage<br/>WORM)]
```
- **Replica sincrona** nello stesso sito o regione: nessuna perdita di dati, ma aggiunge latenza a ogni scrittura.
- **Replica asincrona** verso un sito di disaster recovery lontano: nessuna latenza aggiunta, ma in caso di disastro si perdono gli ultimi secondi.
- **Failover automatico** (es. Patroni per PostgreSQL), piano di **disaster recovery** documentato ed **esercitazioni periodiche**.
- Lo **store-and-forward** all'edge è già un buffer di continuità: se il centro è irraggiungibile, i gateway conservano i dati e li inviano dopo.
- In cloud (PSN o cloud qualificato): distribuzione su più zone di disponibilità e, per il DR, su più regioni.

**Trade-off da nominare:** sincrona = sicurezza del dato contro latenza; asincrona = prestazioni contro possibile perdita degli ultimi dati.

### 4. Quadro normativo e standard
- **NIS2** (art. 21; D.Lgs. 138/2024): tra le misure minime ci sono espressamente **continuità operativa, gestione dei backup, disaster recovery e gestione delle crisi**.
- **ISO/IEC 27001:2022**, Allegato A: controlli 8.13 (*backup delle informazioni*) e 8.14 (*ridondanza*); **ISO 22301** per il sistema di gestione della continuità operativa.
- **GDPR art. 32**: capacità di ripristinare tempestivamente disponibilità e accesso ai dati personali (qui i dati strutturali non sono personali, ma lo diventano se si aggiungono, per esempio, telecamere).

### 📚 Ripasso consigliato
- [`MIT/studio/03_database_data_analysis_bigdata.md`](../studio/03_database_data_analysis_bigdata.md) — relazionale vs NoSQL, CAP, ACID/BASE.
- [`MIT/studio/04_amministrazione_db_sistemi_operativi.md`](../studio/04_amministrazione_db_sistemi_operativi.md) — backup, replica, alta affidabilità.
- [`MIT/studio/12_nis_network_information_security.md`](../studio/12_nis_network_information_security.md) — misure art. 21 NIS2.

---

## ➡️ Domanda successiva (da preparare)
> *"Per controllare il rispetto dei limiti di peso, il MIT vuole aggiungere sui ponti telecamere che leggono le targhe dei mezzi pesanti. Quali adempimenti richiede il GDPR? Qual è la base giuridica, serve una valutazione d'impatto, e come applicherebbe la privacy by design?"*
