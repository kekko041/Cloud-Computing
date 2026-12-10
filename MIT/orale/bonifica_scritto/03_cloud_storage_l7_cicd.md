# Bonifica Orale #3: Cloud Storage, Load Balancing L7 e Pipeline CI/CD

*Copre le domande errate **Q10** (Pipeline CI) e **Q30** (`Rolling Update` vs `Blue/Green`), e le non date **Q9** (`Object Storage`) e **Q19** (`Load Balancer L7`).*
*Ripasso esteso: [`02_infrastrutture_cloud_onpremise.md`](../../studio/02_infrastrutture_cloud_onpremise.md) e [`05_progettazione_ambienti_cloud.md`](../../studio/05_progettazione_ambienti_cloud.md).*

---

## 🎙️ Domanda Tipo della Commissione
> *«In un'architettura Cloud: in cosa si distingue un **Object Storage** da un filesystem POSIX e da un block storage? Quali informazioni utilizza un **Load Balancer di livello 7** per instradare il traffico HTTP? E, a valle di una pipeline di **Continuous Integration** automatizzata, qual è la differenza tra un rilascio **Rolling Update** e un **Blue/Green**?»*

---

## 1. Object Storage vs Block Storage vs File Storage (Q9)

| Modello | Organizzazione dati | Protocollo / Accesso | Caso d'uso tipico (es. MIT) |
|---|---|---|---|
| **File Storage (NAS / POSIX)** | **Gerarchia ad albero** di directory e file, permessi POSIX/ACL | SMB, NFS, POSIX | Cartelle condivise tra uffici, applicazioni legacy che si aspettano un filesystem montato |
| **Block Storage (SAN / EBS)** | **Volumi a blocchi** grezzi indirizzati a settori; l'OS ci crea sopra un filesystem | iSCSI, NVMe-oF, Fibre Channel | Dischi di Virtual Machine, **database relazionali OLTP** (bassa latenza I/O casuale) |
| **Object Storage (es. S3, MinIO)** | **Spazio dei nomi piatto** (*bucket*): ogni oggetto ha **chiave univoca + dati binari + metadati ricchi** (nessuna gerarchia POSIX reale) | API HTTP/REST (`PUT`, `GET`, `DELETE`) | **Data Lake**, archivio allegati/progetti CAD/BIM, log SIEM, **backup immutabili (WORM/Object Lock)** |

### Punti chiave per l'orale
* **Immutabilità e scalabilità:** nell'Object Storage un file non si modifica "in place" a livello di byte/blocco, si riscrive una nuova versione dell'oggetto. Ciò permette di scalare orizzontalmente a petabyte su cloud (es. PSN) e di attivare facilmente l'**Object Lock (WORM)** contro il ransomware.
* **Trade-off:** latenza maggiore per accessi casuali su piccoli byte rispetto al Block Storage; quindi **mai** usarlo come disco dati live di un RDBMS transazionale.

---

## 2. Load Balancer di Livello 7 vs Livello 4 (Q19)

* **Livello 4 (Trasporto — TCP/UDP):** il Load Balancer instrada i pacchetti guardando esclusivamente **indirizzi IP e porte TCP/UDP** (senza ispezionare il contenuto applicativo). È velocissimo, ma "cieco" rispetto all'HTTP.
* **Livello 7 (Applicativo — HTTP/HTTPS):** termina la connessione (TLS termination), decifra la richiesta HTTP e può decidere il backend in base a elementi applicativi:
  * **Hostname** (`Host: portale.mit.gov.it` vs `api.mit.gov.it`)
  * **Percorso URL (path)** (`/patenti/*` → microservizio Patenti; `/pratiche/*` → microservizio Pratiche)
  * **Header HTTP**, cookie, metodi (`GET` vs `POST`) o parametri di query.
* **Vantaggi di sicurezza:** a livello L7 si possono applicare politiche di **WAF**, **rate limiting** per endpoint, iniezione di header di tracciamento (`X-Request-ID`) e **mTLS** verso i backend interni.
* **Trade-off:** maggiore carico di CPU (terminazione TLS e parsing HTTP) e leggero aumento di latenza rispetto a un bilanciatore L4 puro.

---

## 3. Pipeline di Continuous Integration (CI) Automatizzata (Q10)

* **Errore fatto allo scritto:** pensare che in una CI matura i test e l'analisi qualità possano essere rimandati a una *revisione manuale periodica* prima del rilascio.
* **Principio fondamentale (Shift-Left & Automazione):** ogni `commit`/`pull request` attiva automaticamente la pipeline e **blocca la promozione dell'artefatto** se un controllo fallisce:
  1. **Build riproducibile** (versionamento deterministico di codice e dipendenze, creazione immagine OCI immutabile).
  2. **Test automatici** (Unit test + Integration test secondo la *Test Pyramid*).
  3. **Analisi statica (Linting + SAST)** per qualità del codice e vulnerabilità (es. SQL injection, segreti hardcoded).
  4. **SCA (Software Composition Analysis) & Container Image Scan** per verificare librerie/CVE note.
  5. **Promozione dell'artefatto** firmato nel Registry solo a valle del semaforo verde (*Quality Gate*).

---

## 4. Strategie di Rilascio: `Rolling Update` vs `Blue/Green` (Q30)

* **Errore fatto allo scritto:** aver descritto il Blue/Green al posto del Rolling Update.

```mermaid
flowchart LR
    subgraph "Rolling Update (In-place graduale)"
        direction TB
        R1["v1 | v1 | v1 | v1"] --> R2["v2 | v2 | v1 | v1"] --> R3["v2 | v2 | v2 | v2"]
    end

    subgraph "Blue/Green (Switch su doppio ambiente)"
        direction TB
        LB[Router / Load Balancer] -->|100% traffico prima| Blue[Ambiente BLUE v1]
        LB -.->|Switch atomico dopo test| Green[Ambiente GREEN v2]
    end
```

| Strategia | Come funziona | Vantaggi | Svantaggi / Trade-off |
|---|---|---|---|
| **Rolling Update** *(default Kubernetes)* | Sostituisce **gradualmente** le istanze `v1` con `v2` (a lotti), rispettando i vincoli `maxUnavailable` e `maxSurge` e verificando `readinessProbe`. | Non richiede il raddoppio completo dell'infrastruttura. | Durante la transizione `v1` e `v2` **coesistono** (API e DB devono essere retrocompatibili!); rollback più lento. |
| **Blue/Green** | Mantiene **due ambienti completi** (`Blue` attivo, `Green` nuovo). Testato `Green`, sposta il **100% del traffico in un unico passaggio** sul Load Balancer. | **Rollback istantaneo** (basta rispostare il traffico su `Blue`); zero coesistenza di versioni per l'utente. | **Costo raddoppiato** delle risorse di calcolo durante il rilascio; attenzione alle migrazioni di schema DB condiviso. |
| **Canary Release** | Invia prima una piccola % di traffico (es. 5%) a `v2`, monitora errori/latenza (SLI/SLO), poi estende al 100%. | Riduce il *blast radius* di eventuali bug in produzione. | Richiede routing L7/Service Mesh e osservabilità avanzata. |
| **Recreate** | Spegne tutte le istanze `v1`, poi avvia `v2`. | Semplicissimo, nessuna coesistenza. | **Downtime garantito** (inaccettabile su servizi critici PA/NIS2). |
