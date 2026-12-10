# Simulazione Orale #5: IoT per il Monitoraggio Strutturale di Ponti e Viadotti

*Domanda interdisciplinare (M06 Machine learning/IoT/IA, M02 Infrastrutture on-premise e cloud, M07 Cybersecurity, M12 NIS) — sessione di simulazione interattiva dell'11/12/2026.*

## 📝 Domanda della Commissione
> *"Il MIT vuole installare sensori IoT su circa 500 ponti e viadotti per il monitoraggio strutturale (vibrazioni, deformazioni, temperatura). Descriva l'architettura dal sensore fino al sistema centrale, i protocolli di comunicazione che sceglierebbe, e i principali rischi di sicurezza dei dispositivi IoT con le relative contromisure."*

---

## 🗣️ Risposta data in simulazione
> *Nessuna risposta fornita: domanda studiata direttamente sulla risposta modello.*

## 📊 Valutazione: non assegnata
Da riprovare a voce dopo aver studiato la risposta modello: chiudi il file e prova a esporla in 3-4 minuti seguendo le tre parti (architettura → protocolli → sicurezza).

### 💡 Come attaccare la domanda se ci si blocca
Ragionare dai vincoli fisici: *"Il sensore è su un ponte, isolato, spesso a batteria e con poca banda → non posso mandare tutto il dato grezzo al centro → serve un livello intermedio (edge) → e un protocollo leggero → e un dispositivo incustodito è fisicamente attaccabile → quindi…"*. Da questa catena escono da sole le tre parti della risposta.

---

## 🏆 La Risposta da 28-30

### 0. Apertura: aggancio al dominio MIT (vale punti)
Il monitoraggio strutturale (*Structural Health Monitoring*, SHM) è centrale per il MIT dopo il crollo del Ponte Morandi (2018): il DL 109/2018 ("Decreto Genova") ha istituito l'**AINOP** (Archivio Informatico Nazionale delle Opere Pubbliche) e le **Linee guida per la classificazione e gestione del rischio dei ponti esistenti** (Consiglio Superiore dei LL.PP., 2020) prevedono il monitoraggio per le opere a rischio più alto. I dati dei sensori alimentano quindi decisioni di sicurezza pubblica: **integrità e disponibilità del dato contano più della riservatezza** (i dati strutturali non sono dati personali).

### 1. Architettura a livelli (dal sensore al centro)

```mermaid
flowchart LR
  subgraph Ponte["Ponte (x500)"]
    S1[Accelerometri MEMS] --> GW
    S2[Estensimetri / fibre ottiche] --> GW
    S3[Inclinometri, termometri] --> GW
    GW["Edge gateway<br/>filtraggio, FFT, anomalie locali,<br/>buffer store-and-forward"]
  end
  GW -- "MQTT su TLS / 4G-5G o fibra<br/>(APN privata)" --> BR[Broker MQTT]
  subgraph Centro["Piattaforma centrale (PSN / cloud qualificato ACN)"]
    BR --> K[Streaming - Kafka]
    K --> TS[(DB time-series)]
    K --> DL[(Data lake)]
    TS --> ML["ML: anomaly detection,<br/>digital twin"]
    ML --> D[Dashboard + allerte]
  end
  D --> AINOP[AINOP / gestori]
```

| Livello | Componenti | Ruolo |
|---|---|---|
| **Campo (device)** | Accelerometri (vibrazioni), estensimetri o fibre ottiche (deformazioni), inclinometri, sensori di temperatura | Misura. Dispositivi *constrained*: poca CPU, poca energia |
| **Edge** | Un gateway per ponte | Le vibrazioni si campionano a centinaia di Hz: **inutile e costoso inviare tutto il grezzo**. L'edge filtra, calcola indicatori (es. frequenze proprie con FFT), rileva anomalie locali e fa **store-and-forward** se la connettività cade |
| **Trasporto** | Rete cellulare 4G/5G (APN privata) o fibra dove disponibile | Collega il gateway al centro |
| **Piattaforma centrale** | Broker MQTT → streaming (Kafka) → DB *time-series* + data lake → ML/digital twin → dashboard e allerte | Storicizzazione, analisi dei trend, modelli predittivi, integrazione con AINOP e con i gestori (es. via PDND) |
| **Hosting** | PSN o cloud qualificato ACN | Coerenza con la Strategia Cloud Italia per dati e servizi strategici/critici |

### 2. Protocolli di comunicazione

**Dal sensore al gateway (corto raggio / basso consumo)**
- Cablato (bus di campo) dove possibile: più affidabile.
- Wireless: **Zigbee / IEEE 802.15.4**, **BLE**, oppure **LoRaWAN** per sensori sparsi a batteria.

**Dal gateway al centro (WAN)**
- **4G/5G**, oppure **NB-IoT / LTE-M** per nodi con pochi dati e lunga autonomia; fibra dove c'è.

**Protocollo applicativo**

| Protocollo | Trasporto | Modello | Sicurezza | Quando |
|---|---|---|---|---|
| **MQTT** | TCP | Publish/subscribe con broker; QoS 0/1/2 | TLS (porta 8883) | **Scelta principale**: leggero, gestisce connessioni instabili, molti dispositivi verso un centro |
| **CoAP** | UDP | Request/response stile REST | DTLS | Dispositivi molto limitati, comunicazione diretta col sensore |
| **HTTP/REST** | TCP | Request/response | TLS | Troppo pesante per il campo; va bene tra piattaforma e sistemi esterni |
| **AMQP / Kafka** | TCP | Code / log distribuito | TLS | Backend: ingestione e streaming ad alto volume |

**Trade-off da nominare**
- **LoRaWAN:** chilometri di portata e anni di batteria, ma banda bassissima → adatto a temperatura/inclinazione, **non** al dato grezzo di vibrazione.
- **Edge vs cloud:** più elaborazione all'edge = meno banda e latenza più bassa, ma più dispositivi "intelligenti" da gestire, aggiornare e proteggere.
- **QoS MQTT:** QoS 1/2 garantisce la consegna ma aumenta overhead e consumo; per le allerte serve almeno QoS 1.

### 3. Rischi di sicurezza IoT e contromisure

Riferimento: **OWASP IoT Top 10**. Esempio classico da citare: la botnet **Mirai** (2016), che ha sfruttato password di default di dispositivi IoT per attacchi DDoS su larga scala.

| Rischio | Contromisura |
|---|---|
| **Credenziali deboli o di default** | Nessuna password di default; **identità univoca per dispositivo** con certificato X.509 e **mTLS** verso il broker |
| **Manomissione fisica** (dispositivo incustodito) | Chiavi in **secure element / TPM** (non estraibili), contenitori anti-manomissione con allarme, disabilitazione delle porte di debug (JTAG/UART) |
| **Firmware vulnerabile, nessun aggiornamento** | **Secure boot** + aggiornamenti **OTA firmati**; inventario e gestione del ciclo di vita dei dispositivi |
| **Dati falsificati o iniettati** (spoofing) | Messaggi autenticati (TLS/DTLS, firma), **controlli di plausibilità** e ridondanza dei sensori: un dato falso può nascondere un pericolo reale o generare un falso allarme |
| **Intercettazione dei dati in transito** | Cifratura TLS/DTLS end-to-end fino al broker |
| **Compromissione che si propaga** (movimento laterale) | **Segmentazione**: APN privata, VLAN, il gateway è l'unico punto di uscita, nessuna porta esposta in ingresso; Zero Trust |
| **Jamming / DoS** | Ridondanza dei collegamenti, store-and-forward all'edge, allerta su perdita di segnale |
| **Attacchi non rilevati** | Log centralizzati verso **SIEM/SOC**, rilevamento di anomalie anche sul comportamento dei dispositivi |

**Trade-off da nominare:** la crittografia costa CPU ed energia su dispositivi limitati → preferire la **crittografia a curve ellittiche (ECC)**, molto più leggera di RSA a parità di sicurezza.

### 4. Quadro normativo e standard
- **NIS2** (Direttiva UE 2022/2555, recepita con D.Lgs. 138/2024): il trasporto stradale è tra i settori ad alta criticità → gestione del rischio, sicurezza della catena di fornitura, notifica degli incidenti (preallarme entro 24 ore).
- **Direttiva CER** (UE 2022/2557): resilienza fisica dei soggetti critici, complementare alla NIS2.
- **Cyber Resilience Act** (Reg. UE 2024/2847): requisiti di sicurezza per i prodotti con elementi digitali, quindi anche per i dispositivi IoT acquistati → da inserire nei capitolati di gara.
- Standard tecnici: **ETSI EN 303 645** (sicurezza IoT consumer, buona base), **IEC 62443** (sicurezza dei sistemi industriali/OT).

### 📚 Ripasso consigliato
- [`MIT/studio/06_machine_learning_iot_ia.md`](../studio/06_machine_learning_iot_ia.md) — IoT, edge computing, protocolli.
- [`MIT/studio/02_infrastrutture_cloud_onpremise.md`](../studio/02_infrastrutture_cloud_onpremise.md) — PSN, cloud qualificato.
- [`MIT/studio/07_cybersecurity_crittografia.md`](../studio/07_cybersecurity_crittografia.md) — TLS, PKI, ECC.
- [`MIT/studio/12_nis_network_information_security.md`](../studio/12_nis_network_information_security.md) — NIS2, notifica incidenti.
- [Simulazione #1](01_piattaforma_infrastrutture_critiche.md) — stesso dominio, taglio architetturale complessivo.

---

## ➡️ Domanda successiva (da preparare)
> *"Con i dati raccolti da questi sensori, come costruirebbe un modello per individuare anomalie strutturali? Approccio supervisionato o non supervisionato, e perché? Come valuterebbe la qualità del modello, considerando che i guasti reali sono rarissimi?"*
