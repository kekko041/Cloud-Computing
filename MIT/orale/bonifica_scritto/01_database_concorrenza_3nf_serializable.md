# Bonifica Orale #1: Database Relazionali — Isolamento `Serializable` e Terza Forma Normale (3NF)

*Copre i quesiti non dati allo scritto **Q37** (3NF) e **Q38** (Livello di isolamento `Serializable`).*
*Ripasso esteso: [`03_database_data_analysis_bigdata.md`](../../studio/03_database_data_analysis_bigdata.md).*

---

## 🎙️ Domanda Tipo della Commissione
> *«Che cosa garantisce formalmente il livello di isolamento **Serializable** rispetto ai livelli inferiori, e qual è il principale compromesso pratico? Inoltre, nella progettazione relazionale, cosa aggiunge la **Terza Forma Normale (3NF)** rispetto alla **2NF**?»*

> **Nota strategica (Prof. Pinna):** su concorrenza e basi di dati evita definizioni vaghe ("è più sicuro"). Usa le definizioni formali di **serializzabilità (conflict-serializability)**, **anomalie transazionali** e **dipendenze transitive**.

---

## Parte A — Livello di Isolamento `Serializable` (Q38)

### 1. Definizione formale (1 frase netta)
**`Serializable`** è il massimo livello di isolamento previsto dallo standard SQL: garantisce che l'esito complessivo dell'esecuzione concorrente (interleaved) di un insieme di transazioni sia **equivalente a quello di almeno una qualche esecuzione seriale** (eseguite una dopo l'altra, senza sovrapposizioni) delle medesime transazioni.

### 2. Anomalie prevenute rispetto ai livelli inferiori
Le transazioni concorrenti senza isolamento adeguato possono generare quattro anomalie classiche:
1. **Dirty Read:** una transazione legge dati modificati da un'altra transazione non ancora committata (che potrebbe poi fare `ROLLBACK`).
2. **Non-Repeatable Read:** all'interno della stessa transazione, due `SELECT` identiche sulla stessa riga restituiscono valori diversi perché un'altra transazione l'ha modificata e committata nel frattempo.
3. **Phantom Read:** due `SELECT` con la stessa clausola `WHERE` restituiscono un numero diverso di righe perché un'altra transazione ha inserito o cancellato righe compatibili col filtro.
4. **Write Skew (anomalia di serializzazione):** due transazioni leggono uno stato condiviso consistente, modificano righe disgiunte e al commit violano un invariante globale.

| Livello SQL | Dirty Read | Non-Repeatable Read | Phantom Read | Write Skew |
|---|---|---|---|---|
| `READ UNCOMMITTED` | Possibile | Possibile | Possibile | Possibile |
| `READ COMMITTED` | Prevenuta | Possibile | Possibile | Possibile |
| `REPEATABLE READ` | Prevenuta | Prevenuta | Possibile (in standard SQL) | Possibile (es. Snapshot Isolation) |
| **`SERIALIZABLE`** | **Prevenuta** | **Prevenuta** | **Prevenuta** | **Prevenuta** |

### 3. Meccanismo tecnico di implementazione
I DBMS realizzano `Serializable` principalmente tramite due strategie:
* **Two-Phase Locking stretto (Strict 2PL + Predicate/Range Locks):** blocca non solo le righe lette/scritte, ma anche gli intervalli di indice per impedire inserimenti "fantasma".
* **Serializable Snapshot Isolation (SSI, es. PostgreSQL):** ottimistico, basato su MVCC (Multi-Version Concurrency Control); traccia le dipendenze di lettura/scrittura (*rw-antidependencies*) e fa **abortire con errore di serializzazione** (`SQLSTATE 40001`) una delle transazioni se rileva un ciclo pericoloso, imponendo il *retry* lato applicativo.

### 4. Esempio concreto nel dominio MIT
Immagina il sistema di **assegnazione fasce orarie / autorizzazioni per trasporti eccezionali** su un ponte con limite massimo di transiti simultanei (invariante: max 1 trasporto eccezionale per fascia). Con `REPEATABLE READ` (o Snapshot Isolation), due operatori potrebbero leggere contemporaneamente `0` trasporti prenotati nella stessa fascia e inserire due righe diverse violando il vincolo. Solo **`SERIALIZABLE`** impedisce il *write skew* e preserva l'invariante di sicurezza.

### 5. Trade-off
* **Correttezza assoluta vs Throughput/Latenza:** `SERIALIZABLE` riduce il parallelismo (attese su lock nel 2PL) o aumenta il tasso di `ABORT`/retry in caso di alta contesa (SSI).
* **Regola ingegneristica:** si usa `READ COMMITTED` (o `REPEATABLE READ`) per la maggioranza delle operazioni e si riserva `SERIALIZABLE` alle sole transazioni con **invarianti critici su più righe/tabelle** (gestendo sempre una logica di *retry* idempotente lato applicazione).

---

## Parte B — Terza Forma Normale (3NF) vs 2NF e BCNF (Q37)

### 1. Definizione progressiva
* **1NF (Prima Forma Normale):** tutti gli attributi contengono valori atomici (niente gruppi ripetuti o liste in una cella) ed esiste una chiave primaria.
* **2NF (Seconda Forma Normale):** è in 1NF **e** elimina le **dipendenze parziali** — nessun attributo non-chiave dipende solo da *una parte* di una chiave candidata composta.
* **3NF (Terza Forma Normale):** è in 2NF **e** elimina le **dipendenze transitive** degli attributi non-chiave dalla chiave primaria. Formalmente: per ogni dipendenza funzionale non banale $X \to A$, o $X$ è superchiave oppure $A$ è un attributo primo (parte di una chiave candidata).
* **BCNF (Boyce-Codd):** più restrittiva della 3NF; richiede che *ogni* determinante $X$ di una dipendenza non banale $X \to A$ sia una **superchiave** (senza l'eccezione per $A$ attributo primo).

### 2. Esempio pratico nel dominio MIT (Anomalie evitate)
Consideriamo la tabella `ISPEZIONI_VIADOTTI`:
`(ID_Ispezione, ID_Viadotto, Nome_Regione, CAP_Sede_Compartimento, Nome_Compartimento)`
* `ID_Ispezione` $\to$ `ID_Viadotto` $\to$ `ID_Compartimento` $\to$ `Nome_Compartimento`
Qui `Nome_Compartimento` non dipende direttamente dalla chiave `ID_Ispezione`, ma **transitivamente** tramite `ID_Compartimento` (attributo non-chiave).
* **Senza 3NF** abbiamo tre anomalie:
  * *Ridondanza:* il nome del compartimento viene ripetuto in migliaia di ispezioni.
  * *Anomalia di aggiornamento:* se il compartimento cambia denominazione, devo aggiornare migliaia di righe (rischio inconsistenza).
  * *Anomalia di cancellazione:* se elimino l'unica ispezione di quel compartimento, perdo anche l'anagrafica del compartimento.
* **Con 3NF:** separo l'entità `COMPARTIMENTI(ID_Compartimento, Nome_Compartimento, ...)` collegata tramite **chiave esterna (Foreign Key)**.

### 3. Trade-off: Normalizzazione (OLTP) vs Denormalizzazione (OLAP/BI)
* **Sistemi transazionali (OLTP):** puntare almeno alla **3NF** garantisce integrità referenziale, zero anomalie di scrittura e coerenza dei dati.
* **Sistemi analitici / Data Warehouse (OLAP, es. reporting MIT/Lazzaretti):** la 3NF moltiplica il numero di `JOIN` rallentando le query di aggregazione su milioni di righe; in quel contesto si applica una **denormalizzazione controllata** (es. *Star Schema*) accettando ridondanza in lettura per guadagnare prestazioni.
