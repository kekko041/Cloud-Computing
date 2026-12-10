# Bonifica Orale #2: Ingegneria del Software, API REST, SOLID e Verifica JWT

*Copre la risposta errata **Q5** (`POST` → `201 Created`) e le domande non date **Q35** (`Dependency Inversion`), **Q36** (`Validazione JWT`) e **Q54** (`Alta coesione / Basso accoppiamento`).*
*Ripasso esteso: [`01_ingegneria_software_devops.md`](../../studio/01_ingegneria_software_devops.md) e [`04_jwt_struttura_verifica_furto.md`](../../simulazione_orale/04_jwt_struttura_verifica_furto.md).*

---

## 🎙️ Domanda Tipo della Commissione
> *«In un servizio REST del MIT, quando una richiesta `POST` crea con successo una nuova risorsa, quale codice HTTP e quale header è appropriato restituire? Se l'endpoint è protetto tramite JWT emesso da un Identity Provider attendibile, quali verifiche deve eseguire il backend sul token? Infine, perché puntiamo ad alta coesione e basso accoppiamento, e come interviene il principio di Dependency Inversion?»*

---

## 1. Semantica HTTP nella creazione risorse via `POST` (Q5)

* **Errore fatto allo scritto:** aver scelto `200 OK` ritenendo che `POST` non abbia un codice specifico di creazione.
* **Risposta corretta:** quando una `POST` crea sincronamente una nuova risorsa sul server, lo standard HTTP (RFC 9110) prevede:
  * **Status code `201 Created`**
  * **Header `Location`** contenente l'URI della risorsa appena creata (es. `Location: /api/v1/pratiche/2026-0412`)
  * Eventualmente nel body la rappresentazione JSON della risorsa creata (o i suoi identificativi).

### Distinzione rapida dei codici `2xx` per l'orale
| Codice HTTP | Significato esatto | Quando usarlo in una API REST |
|---|---|---|
| **`200 OK`** | Richiesta riuscita (lettura o azione senza creazione) | `GET`, `PUT`/`PATCH` che restituisce la risorsa aggiornata |
| **`201 Created`** | **Nuova risorsa creata** sincronamente | **`POST` di creazione** (+ header `Location`) |
| **`202 Accepted`** | Richiesta presa in carico, **elaborazione asincrona/differita** | Batch pesanti, generazione report, workflow su coda |
| **`204 No Content`** | Successo senza corpo di risposta | `DELETE` o `PUT` che non restituisce payload |

---

## 2. Validazione Completa di un JWT lato Backend (Q36)

* **Errore potenziale da evitare all'orale:** controllare *solo* firma ed `exp` non basta! Se un backend accetta un token valido firmato dallo stesso IdP ma destinato a *un altro servizio* (o emesso da un issuer diverso), è vulnerabile ad attacchi di **confused deputy / token replay cross-service**.
* **Checklist obbligatoria delle verifiche stateless sul backend (RFC 7519 / RFC 8725):**
  1. **Algoritmo (`alg`) da allowlist esplicita:** verificare che sia quello atteso (es. `RS256` o `ES256`), rifiutando categoricamente `alg: none` e prevenendo attacchi di *algorithm confusion* (`RS256` vs `HS256`).
  2. **Firma crittografica:** verificata con la chiave pubblica dell'IdP recuperata dall'endpoint **JWKS** (selezionata via `kid` nell'header).
  3. **Validità temporale (`exp`, `nbf`, `iat`):** rifiutare token scaduti (`exp`) o non ancora validi (`nbf`), tollerando solo un piccolo *clock skew* (es. 30-60s).
  4. **Issuer (`iss`):** deve coincidere esattamente con l'Identity Provider atteso (es. l'IdP SPID/CIE o PDND configurato).
  5. **Audience (`aud`):** deve contenere l'identificativo esatto di *questo* servizio/API MIT, impedendo che un token rubato o ottenuto per l'App X venga riusato sul Servizio Y.
  6. **Autorizzazione applicativa:** verificare `scope` / ruoli e controllare che l'identità nel `sub` abbia diritto alla specifica risorsa richiesta (prevenzione **BOLA/IDOR**, #1 OWASP API Top 10).

> **Approfondimento completo** su struttura `header.payload.signature`, JWS vs JWE e contromisure al furto del token (durata breve, refresh token, BFF, DPoP/mTLS): [`04_jwt_struttura_verifica_furto.md`](../../simulazione_orale/04_jwt_struttura_verifica_furto.md).

---

## 3. Modularità: Alta Coesione e Basso Accoppiamento (Q54)

### Definizioni precise
* **Coesione (interna al modulo):** misura quanto gli elementi *dentro* uno stesso modulo (classi, metodi, funzioni) collaborano a un'unica responsabilità ben definita (*Single Responsibility*). **Alta coesione** significa che il modulo fa *una cosa sola e la fa bene*.
* **Accoppiamento (tra moduli):** misura il grado di dipendenza diretta di un modulo dai dettagli implementativi interni di altri moduli. **Basso accoppiamento** significa dipendenze minime, esplicite e mediate da interfacce stabili.

### Perché favoriscono manutenibilità ed evoluzione
* **Localizzazione dei cambiamenti:** se devo modificare il motore di persistenza o il formato di notifica (es. passare da PEC a Send/App IO), modifico un solo modulo coeso senza effetto domino (*ripple effect*) sul resto del codice.
* **Testabilità:** moduli piccoli e disaccoppiati sono testabili in isolamento tramite **unit test** rapidi (base della *Test Pyramid*) usando *mock/stub*.
* **Trade-off:** spingere eccessivamente sul disaccoppiamento introducendo troppi strati di astrazione o microservizi prematuri aumenta la complessità di comprensione, il boilerplate e la latenza (es. chiamate di rete invece di chiamate in-memory).

---

## 4. Principio di Dependency Inversion — DIP (Q35)

### Definizione formale (la "D" di SOLID)
1. **I moduli di alto livello** (che contengono le regole di business) **non devono dipendere dai moduli di basso livello** (dettagli tecnici come DB, client HTTP, filesystem). **Entrambi devono dipendere da astrazioni** (interfacce / contratti).
2. **Le astrazioni non devono dipendere dai dettagli**; **sono i dettagli a dipendere dalle astrazioni** (e attenzione: l'interfaccia appartiene logicamente al livello *alto*/dominio che la definisce per i propri bisogni, non al modulo di basso livello!).

L'implementazione concreta viene poi fornita a runtime tramite **Dependency Injection (DI)** (es. nel costruttore).

```mermaid
flowchart LR
    subgraph "Senza DIP (Accoppiamento Forte)"
        A1[Servizio Pratiche MIT<br/>Alto Livello] -->|dipende direttamente da| B1[PostgreSQLRepository<br/>Basso Livello]
    end

    subgraph "Con Dependency Inversion (DIP)"
        A2[Servizio Pratiche MIT<br/>Alto Livello] -->|dipende da| I["«interface»<br/>PraticaRepository"]
        B2[PostgresPraticaRepo<br/>Basso Livello] -.->|implementa| I
        B3[MockPraticaRepo<br/>Test Unitario] -.->|implementa| I
    end
```

### Esempio concreto nel dominio MIT
Un servizio applicativo `GestioneSanzioniService` (alto livello) non istanzia al suo interno `PagoPAClientHttp` o `OracleDbDriver`:
* Definisce un'interfaccia astratta `PaymentGateway` (con metodo `creaAvvisoPagamento(...)`).
* Riceve l'implementazione concreta (es. `PagoPAGateway` in produzione, `FakePaymentGateway` nei test automatici CI) tramite **constructor injection**.
* **Vantaggio diretto per il Prof. Pinna:** le proprietà di correttezza della logica di business possono essere ragionate e verificate formalmente sul contratto dell'interfaccia, indipendentemente dal driver o dall'infrastruttura sottostante.
