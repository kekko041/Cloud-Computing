# Simulazione Orale #6: Machine Learning per l'Individuazione di Anomalie Strutturali

*Domanda di approfondimento (M06 Machine learning/IoT/IA, M08 Business intelligence e data mining) — segue la [Simulazione #5](05_iot_monitoraggio_strutturale_ponti.md). Sessione di simulazione interattiva dell'11/12/2026.*

## 📝 Domanda della Commissione
> *"Con i dati raccolti da questi sensori, come costruirebbe un modello per individuare anomalie strutturali? Approccio supervisionato o non supervisionato, e perché? Come valuterebbe la qualità del modello, considerando che i guasti reali sono rarissimi?"*

---

## 🗣️ Risposta data in simulazione
> *Nessuna risposta fornita: domanda studiata direttamente sulla risposta modello.*

## 📊 Valutazione: non assegnata
Da riprovare a voce dopo lo studio: esporre in 3-4 minuti le tre parti (scelta dell'approccio → pipeline e algoritmi → valutazione).

### 💡 Come attaccare la domanda se ci si blocca
Partire dal dato: *"I guasti sono rarissimi → non ho esempi etichettati di 'ponte danneggiato' → non posso addestrare un classificatore classico → imparo com'è il comportamento **normale** e segnalo ciò che se ne discosta → e per valutarlo l'accuratezza non basta, perché un modello che dice sempre 'tutto ok' avrebbe il 99,9%…"*. Da questa catena escono le tre parti della risposta.

---

## 🏆 La Risposta da 28-30

### 1. Supervisionato o non supervisionato? → Non supervisionato (o semi-supervisionato)
- **Il problema:** è un caso di **anomaly detection** con **classi estremamente sbilanciate**. Esempi reali di danno strutturale non ce ne sono quasi, quindi un modello supervisionato non avrebbe di che imparare.
- **La scelta:** approccio **semi-supervisionato** (*novelty detection*): si addestra il modello **solo sui dati di funzionamento normale** e si segnala come anomalo ciò che se ne discosta.
- **Supervisionato solo come complemento**, se si riescono a ottenere etichette:
  - danni **simulati** con modelli a elementi finiti o con un *digital twin* del ponte;
  - eventi storici documentati, etichettati da ingegneri strutturisti;
  - dataset di riferimento della letteratura SHM, per esempio il **ponte Z24** in Svizzera, su cui sono stati indotti danni progressivi prima della demolizione.

| Approccio | Pro | Contro |
|---|---|---|
| **Supervisionato** | Preciso sui guasti che conosce; metriche facili da calcolare | Servono molti esempi etichettati di guasto, che non esistono; non riconosce guasti mai visti |
| **Non / semi-supervisionato** | Basta il dato "normale", abbondante; può scoprire anomalie nuove | Più falsi allarmi; una deviazione non è per forza un danno; più difficile da valutare |

### 2. La pipeline
```mermaid
flowchart LR
  A[Dati grezzi sensori] --> B["Pulizia<br/>dati mancanti, sincronizzazione,<br/>guasti del sensore"]
  B --> C["Feature<br/>frequenze proprie (FFT), RMS,<br/>picchi, trend deformazioni"]
  C --> D["Rimozione effetti ambientali<br/>temperatura, carico di traffico"]
  D --> E["Modello di normalità<br/>PCA, Isolation Forest,<br/>autoencoder"]
  E --> F["Punteggio di anomalia<br/>+ soglia"]
  F --> G["Allerta → verifica<br/>dell'ingegnere"]
```

Tre passaggi che fanno la differenza:
1. **Distinguere il guasto del sensore dall'anomalia strutturale.** Un sensore rotto produce dati strani ma il ponte sta bene: servono controlli di plausibilità e il confronto tra sensori vicini (ridondanza).
2. **Togliere gli effetti ambientali.** La temperatura cambia la rigidezza della struttura e quindi le sue frequenze proprie: in inverno un ponte sano "vibra diversamente" che in estate. Se non si modella questo effetto, il modello confonde le stagioni con i danni. È il classico caso di **correlazione vs causalità** (punto gradito all'Ing. Lazzaretti).
3. **L'uomo resta nel ciclo.** Il modello genera un'allerta, la decisione (chiudere un ponte, limitare il traffico) resta all'ingegnere.

**Algoritmi, dal più semplice al più complesso**

| Algoritmo | Idea | Nota |
|---|---|---|
| **Statistica di base** (carte di controllo, z-score, distanza di Mahalanobis) | Segnala i valori fuori dalla variabilità normale | Semplice e spiegabile: **il punto di partenza** |
| **PCA** | Proietta i dati sulle componenti principali; un errore di ricostruzione alto indica anomalia | Classico nello SHM, gestisce bene la correlazione tra sensori |
| **Isolation Forest** | Isola i punti con partizioni casuali; le anomalie si isolano in pochi passi | Veloce, funziona bene in alta dimensionalità |
| **One-Class SVM** | Traccia un confine attorno ai dati normali | Sensibile ai parametri, scala peggio |
| **Autoencoder** (anche LSTM per le serie temporali) | Rete neurale che impara a ricostruire il normale; un errore di ricostruzione alto indica anomalia | Potente su pattern complessi, ma poco spiegabile |

**Trade-off da nominare:** in un contesto di sicurezza pubblica e PA, la **spiegabilità** vale quanto la prestazione. Meglio partire da modelli semplici e interpretabili e passare a quelli complessi solo se portano un guadagno misurabile.

### 3. Come valutare il modello se i guasti sono rarissimi
- **L'accuratezza è fuorviante** (*paradosso dell'accuratezza*): se lo 0,1% dei casi è anomalo, un modello che risponde sempre "normale" ha il 99,9% di accuratezza e non serve a nulla.
- **Metriche giuste**, partendo dalla **matrice di confusione**:
  - **Recall** (quante anomalie vere trovo): la priorità, perché un **falso negativo** è un pericolo non visto.
  - **Precision** (quante allerte sono vere): se è troppo bassa arrivano troppi falsi allarmi, gli operatori smettono di fidarsi (*alert fatigue*) e il sistema diventa inutile.
  - **F1** (o F-beta con beta > 1, per pesare di più la recall) e **PR-AUC**, più informativa della ROC-AUC quando le classi sono sbilanciate.
- **Scelta della soglia** in base al **costo asimmetrico degli errori**: un falso negativo (crollo non previsto) costa molto più di un falso positivo (un'ispezione in più).
- **Come procurarsi i casi di test che mancano:**
  - anomalie **sintetiche** iniettate nei dati;
  - danni simulati con il modello a elementi finiti;
  - eventi storici etichettati dagli esperti.
- **Niente data leakage:** con le serie temporali la divisione tra training e test va fatta **in ordine di tempo** (addestro sul passato, valuto sul futuro, es. *walk-forward validation*), mai con un rimescolamento casuale.

### 4. In esercizio (MLOps)
- **Monitoraggio della deriva** (*concept drift*): invecchiamento della struttura, interventi di manutenzione, nuovi carichi di traffico cambiano il "normale" → riaddestramento periodico.
- Versionamento di dati e modelli, log delle predizioni per l'audit.

### 5. Quadro normativo
- **AI Act** (Reg. UE 2024/1689): un sistema di IA usato come **componente di sicurezza nella gestione del traffico stradale e delle infrastrutture critiche** rientra tra i sistemi **ad alto rischio** (Allegato III). Obblighi: gestione del rischio, qualità e governance dei dati, documentazione tecnica, log, **sorveglianza umana**, accuratezza e robustezza. ⚠️ L'applicazione di questi obblighi era prevista dal 2 agosto 2026, ma il pacchetto **Digital Omnibus** ne ha proposto il rinvio: verificare lo stato aggiornato prima dell'orale.
- **Legge 132/2025** (legge italiana sull'IA) e **Linee guida AgID per l'adozione dell'IA nella PA** (vedi `AGID/pdf/`).
- Collegamento con la **NIS2**: il modello e la sua pipeline fanno parte del sistema da proteggere (es. attacchi di *data poisoning* sui dati di addestramento).

### 📚 Ripasso consigliato
- [`MIT/studio/06_machine_learning_iot_ia.md`](../studio/06_machine_learning_iot_ia.md) — supervisionato/non supervisionato, confusion matrix, data leakage, AI Act.
- [`MIT/studio/08_business_intelligence_data_mining.md`](../studio/08_business_intelligence_data_mining.md) — clustering, correlazione vs causalità.

---

## ➡️ Domanda successiva (da preparare)
> *"I dati di questi sensori vanno conservati per anni. Che tipo di database userebbe: relazionale, NoSQL o time-series? Come si colloca la scelta rispetto al teorema CAP, e come garantirebbe backup e continuità del servizio?"*
