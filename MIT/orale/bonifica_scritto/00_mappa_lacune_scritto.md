# Bonifica delle Lacune dello Scritto per l'Orale — Mappa Diagnostica (MIT-EPI)

Analisi mirata della prova scritta del **06/10/2026** (punteggio **22,3/30**, soglia 21/30: **46 corrette, 7 errate, 7 non date**) finalizzata alla preparazione del **colloquio orale** (Art. 7 del bando).

> **Obiettivo:** chiudere in modo definitivo i 14 argomenti su cui allo scritto si è verificato un errore (`-0,10`) o una mancata risposta (`0`), trasformandoli in risposte orali rigorose da 28–30/30 secondo il metodo di [`00_metodo_e_struttura_colloquio.md`](../00_metodo_e_struttura_colloquio.md) e il profilo della commissione in [`analisi_commissione_epi.md`](../../documentazione/analisi_commissione_epi.md).

---

## Quadro delle 14 Domande da Bonificare

### A. Le 7 Risposte Errate (`-0,1/0,5`)
| # Scritto | Argomento | Errore commesso | Risposta esatta | Scheda Orale |
|---|---|---|---|---|
| **Q5** | API REST — `POST` creazione risorsa | Scelto `200 OK` sostenendo che `POST` non ha un codice dedicato | **`201 Created`** + header `Location` con URI della nuova risorsa | [`02_ingegneria_sw_api_solid_jwt.md`](02_ingegneria_sw_api_solid_jwt.md) |
| **Q10** | Pipeline CI automatizzata | Demandare test e qualità a revisione manuale periodica | **Build riproducibile + test automatici + SAST/sicurezza** prima di promuovere l'artefatto | [`03_cloud_storage_l7_cicd.md`](03_cloud_storage_l7_cicd.md) |
| **Q11** | Permessi speciali Unix | Confuso con `sticky bit` | **`SetUID`** (esegue il file con i privilegi del proprietario) | [`04_linux_operativo_data_mining.md`](04_linux_operativo_data_mining.md) |
| **Q24** | Data Mining — Classificazione | Scelta la definizione di clustering (senza classi note) | **Assegnare ogni record a una tra classi predefinite** (supervisionato) | [`04_linux_operativo_data_mining.md`](04_linux_operativo_data_mining.md) |
| **Q30** | Strategia `Rolling Update` | Scelta la definizione di *Blue/Green* (due ambienti completi) | **Sostituzione graduale** delle istanze con limiti su indisponibilità e capacità aggiuntiva | [`03_cloud_storage_l7_cicd.md`](03_cloud_storage_l7_cicd.md) |
| **Q52** | `systemd` — avvio al boot | Scelto `systemctl start` (avvio immediato one-shot) | **`systemctl enable`** (abilitazione persistente al boot) | [`04_linux_operativo_data_mining.md`](04_linux_operativo_data_mining.md) |
| **Q60** | Sintassi `crontab` (5 campi) | Scelto `Secondo, minuto, ora, ...` (6 campi/secondi inesistenti) | **`Minuto, ora, giorno del mese, mese, giorno della settimana`** | [`04_linux_operativo_data_mining.md`](04_linux_operativo_data_mining.md) |

### B. Le 7 Risposte Non Date (`0/0,5`)
| # Scritto | Argomento | Concetto chiave corretto | Scheda Orale |
|---|---|---|---|
| **Q9** | Object Storage vs Filesystem/Block | Chiavi in spazio dei nomi piatto + dati + metadati, nessuna gerarchia POSIX | [`03_cloud_storage_l7_cicd.md`](03_cloud_storage_l7_cicd.md) |
| **Q19** | Load Balancer Livello 7 (HTTP) | Routing su attributi applicativi: `Host`, path URL, header HTTP | [`03_cloud_storage_l7_cicd.md`](03_cloud_storage_l7_cicd.md) |
| **Q35** | Dependency Inversion (SOLID) | Modulo alto livello dipende da astrazione/interfaccia + injection dell'implementazione | [`02_ingegneria_sw_api_solid_jwt.md`](02_ingegneria_sw_api_solid_jwt.md) |
| **Q36** | Verifica sicura JWT | Firma **+** `exp`/`nbf` **+** `iss` (issuer) **+** `aud` (audience) + controllo `alg` | [`02_ingegneria_sw_api_solid_jwt.md`](02_ingegneria_sw_api_solid_jwt.md) |
| **Q37** | Terza Forma Normale (3NF) | Oltre alla 2NF, elimina le **dipendenze transitive** degli attributi non chiave | [`01_database_concorrenza_3nf_serializable.md`](01_database_concorrenza_3nf_serializable.md) |
| **Q38** | Isolamento `Serializable` | Esito concorrente equivalente a un qualche **ordine seriale** delle transazioni | [`01_database_concorrenza_3nf_serializable.md`](01_database_concorrenza_3nf_serializable.md) |
| **Q54** | Modularità software | **Alta coesione interna** + **basso accoppiamento** tra moduli | [`02_ingegneria_sw_api_solid_jwt.md`](02_ingegneria_sw_api_solid_jwt.md) |

---

## Ordine di Studio Consigliato per Massimizzare il Voto Orale

1. **Priorità 1 — [`01_database_concorrenza_3nf_serializable.md`](01_database_concorrenza_3nf_serializable.md):** alta probabilità di approfondimento da parte del **Prof. Pinna** (concorrenza, equivalenza seriale, dipendenze funzionali) e dell'**Ing. Lazzaretti** (modellazione basi dati).
2. **Priorità 2 — [`02_ingegneria_sw_api_solid_jwt.md`](02_ingegneria_sw_api_solid_jwt.md):** copre progettazione software, REST e validazione JWT (tema già emerso anche nella [Simulazione #4](../../simulazione_orale/04_jwt_struttura_verifica_furto.md)).
3. **Priorità 3 — [`03_cloud_storage_l7_cicd.md`](03_cloud_storage_l7_cicd.md):** architettura Cloud Native, Kubernetes e pipeline DevSecOps.
4. **Priorità 4 — [`04_linux_operativo_data_mining.md`](04_linux_operativo_data_mining.md):** risposte rapide e senza esitazioni su Linux operativo e distinzione supervisionato/non supervisionato.
