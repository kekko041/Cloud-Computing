# Bonifica Orale #4: Linux Operativo e Classificazione vs Clustering

*Copre le domande errate **Q11** (`SetUID` vs `sticky bit`), **Q24** (`Classificazione` vs `Clustering`), **Q52** (`systemctl enable` vs `start`) e **Q60** (`crontab` a 5 campi).*
*Ripasso esteso: [`04_amministrazione_db_sistemi_operativi.md`](../../studio/04_amministrazione_db_sistemi_operativi.md) e [`08_business_intelligence_data_mining.md`](../../studio/08_business_intelligence_data_mining.md).*

---

## 🎙️ Domanda Tipo della Commissione
> *«Su Linux, che differenza c'è tra **SetUID** e **sticky bit**, tra **`systemctl start`** e **`systemctl enable`**, e cosa rappresentano i 5 campi temporali di **`crontab`**? Chiudendo sul Data Mining: qual è la differenza netta tra **classificazione** e **clustering**?»*

---

## 1. Permessi Speciali Unix/Linux: `SetUID` vs `SetGID` vs `Sticky Bit` (Q11)

* **Errore fatto allo scritto:** confuso il `SetUID` con lo `sticky bit`.

Oltre ai 9 bit standard (`rwx` per User, Group, Others — es. `750`), Linux prevede un **quarto ottetto iniziale** con 3 permessi speciali:

| Bit Speciale | Valore Ottale | Simbolo (`ls -l`) | Effetto su File / Directory | Esempio classico & Rischio Sicurezza |
|---|---|---|---|---|
| **SetUID (SUID)** | **`4`** (`4755`) | **`s`** su `x` utente (`-rwsr-xr-x`) | L'eseguibile gira con i **privilegi del proprietario del file** (spesso `root`), non di chi lo lancia. | `/usr/bin/passwd` (deve scrivere `/etc/shadow`). **Rischio:** vettore critico di *Privilege Escalation* → va minimizzato nei server PA e disabilitato nei container non privilegiati. |
| **SetGID (SGID)** | **`2`** (`2775`) | **`s`** su `x` gruppo (`drwxrwsr-x`) | Su file: gira coi privilegi del gruppo. **Su directory:** i nuovi file ereditano automaticamente il **gruppo della directory**. | Cartelle di lavoro condivise fra team di sviluppo/uffici. |
| **Sticky Bit** | **`1`** (`1777`) | **`t`** su `x` altri (`drwxrwxrwt`) | **Su directory:** tutti possono creare file, ma **solo il proprietario del file (o della dir / root) può cancellarlo o rinominarlo**. | `/tmp` — impedisce a un utente di cancellare i file temporanei di un altro utente. |

> **Formula mnemonica per l'orale:** **SUID** = *impersonificazione del proprietario all'esecuzione*; **Sticky Bit** = *protezione da cancellazione in directory condivise come `/tmp`*.

---

## 2. Gestione Servizi `systemd`: `start` vs `enable` (Q52)

* **Errore fatto allo scritto:** aver indicato `systemctl start` per l'avvio automatico al boot.

| Comando | Effetto immediato? | Sopravvive al riavvio (`reboot`)? | Cosa fa sotto il cofano |
|---|---|---|---|
| **`systemctl start nginx`** | **Sì** (avvia ora) | **No** | Lancia il demone nella sessione corrente. |
| **`systemctl enable nginx`** | **No** (non lo avvia subito!) | **Sì** | Crea il symlink nei target di boot (es. `multi-user.target.wants`) per l'avvio automatico al boot. |
| **`systemctl enable --now nginx`** | **Sì** | **Sì** | Esegue **entrambi** in un solo comando (best practice operativa). |
| **`systemctl status nginx`** | Sola lettura | — | Mostra stato (`active/running`), PID, ultimi log `journald` e se è `enabled/disabled`. |

---

## 3. Sintassi di `crontab` — I 5 Campi Temporali (Q60)

* **Errore fatto allo scritto:** aver pensato che il primo campo fossero i *secondi*. Il cron classico POSIX/Vixie ha **solo 5 campi** (la granularità minima è il **minuto**):

```text
┌───────────── minuto (0 - 59)
│ ┌───────────── ora (0 - 23)
│ │ ┌───────────── giorno del mese (1 - 31)
│ │ │ ┌───────────── mese (1 - 12)
│ │ │ │ ┌───────────── giorno della settimana (0 - 7, dove 0 e 7 = Domenica)
│ │ │ │ │
* * * * *  /percorso/comando_da_eseguire
```

* **Esempio pratico:** `30 2 * * 1 /usr/local/bin/backup.sh` → esegue lo script ogni **lunedì alle 02:30 di notte**.
* **Nota da Senior Engineer:** negli ambienti moderni Linux/PA, per i task di sistema si preferiscono spesso i **`systemd timer`** rispetto a `cron`, perché offrono logging strutturato su `journald`, gestione dipendenze di rete/servizi e *randomized delay* integrato.

---

## 4. Data Mining: Classificazione vs Clustering vs Regressione (Q24)

* **Errore fatto allo scritto:** nella Q24 è stata scelta per la classificazione la definizione del clustering (*"raggruppare record simili senza conoscere in anticipo le classi"*), pur avendo poi risposto correttamente alla Q31 sul clustering. All'orale (con **Lazzaretti** dell'Ufficio Statistica e **Pinna**) questa distinzione va tenuta **netta e chirurgica**:

| Tecnica | Tipo di Apprendimento | Variabile Target (Label) | Output | Esempio concreto MIT |
|---|---|---|---|---|
| **Classificazione** | **Supervisionato** | **Discreta / categorica nota a priori** (esempi già etichettati in training) | Assegna un nuovo record a **una tra $k$ classi predefinite** | Classificare un ponte in rischio `{Basso, Medio, Alto}` o una pratica in `{Conforme, Anomala}` |
| **Regressione** | **Supervisionato** | **Continua numerica** nota a priori | Stima un **valore numerico continuo** | Prevedere il volume di traffico giornaliero o la vita utile residua (in anni) di un'opera |
| **Clustering** | **Non supervisionato** | **Assente** (nessuna etichetta o classe nota in anticipo) | **Scopre gruppi (cluster) omogenei** in base a una metrica di distanza/similarità | Segmentare i tratti stradali per pattern di incidentalità simili o individuare anomalie senza etichette storiche |

> **Frase chiave per chiudere in 10 secondi:** *«La **classificazione** è apprendimento supervisionato perché le classi esistono già nei dati di addestramento; il **clustering** è non supervisionato perché le categorie emergono dai dati stessi senza etichette preliminari.»*
