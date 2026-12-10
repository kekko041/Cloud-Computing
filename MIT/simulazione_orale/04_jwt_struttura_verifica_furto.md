# Simulazione Orale #4: JWT — Struttura, Verifica e Furto del Token

*Domanda di approfondimento (M01 Ingegneria del software, M07 Cybersecurity) — segue la [Simulazione #3](03_autenticazione_autorizzazione_spid_cie.md). Sessione di simulazione interattiva dell'11/12/2026.*

## 📝 Domanda della Commissione
> *"Lei ha citato il JWT. Com'è fatto e come fa il backend a fidarsi di un token senza interrogare ogni volta l'Identity Provider? E se il token viene rubato?"*

---

## 🗣️ Risposta data in simulazione
> Il JWT è composto da header, payload e firma... poi non so come spiegare.

## 📊 Valutazione: ~11/30 (sotto soglia 21)

La struttura in tre parti è giusta, ma la risposta si ferma lì: le altre due domande (verifica e furto) sono rimaste senza risposta. All'orale una risposta così porta quasi sempre a una domanda di aiuto della commissione, e il voto ne risente.

### 💡 Consiglio di metodo: ragionare a voce quando ci si blocca
Partire da ciò che si sa e ricostruire il ragionamento. Esempio: *"C'è una firma, quindi chi la verifica deve avere una chiave. Se la firma è asimmetrica, il backend usa la chiave pubblica dell'IdP e non deve chiamarlo ogni volta…"*. Vale più ricostruire il ragionamento che restare in silenzio, ed è proprio ciò che apprezza il Presidente (profilo metodi formali).

---

## 🏆 La Risposta da 28-30

### 1. Struttura (RFC 7519)
Tre parti codificate in **Base64URL** e separate da punti: `header.payload.signature`.
- **Header**: algoritmo di firma (`alg`, es. RS256 o ES256), tipo (`typ`) e `kid`, l'identificativo della chiave usata.
- **Payload**: i *claim*. Quelli standard:
  - `iss`: chi ha emesso il token.
  - `sub`: il soggetto (es. codice fiscale).
  - `aud`: il destinatario previsto.
  - `exp`, `iat`, `nbf`: scadenza, emissione, validità iniziale.
  - `jti`: identificativo univoco del token.
- **Signature**: firma calcolata su `header.payload`.

⚠️ **Il punto che fa la differenza:** un JWT firmato (JWS) è **codificato, non cifrato**. Chiunque lo intercetti può leggerne il payload → niente dati sensibili dentro (minimizzazione, art. 5 GDPR). Se serve riservatezza si usa il **JWE** (token cifrato).

### 2. Perché il backend si fida senza chiamare l'IdP
- L'IdP firma con la sua **chiave privata**; il backend verifica con la **chiave pubblica**, scaricata una sola volta dall'endpoint **JWKS** (indicato in `/.well-known/openid-configuration`), tenuta in cache e selezionata tramite il `kid`.
- La verifica è quindi **stateless**: nessuna chiamata di rete per ogni richiesta → scala bene (motivo per cui il JWT si usa con i microservizi).
- **Controlli obbligatori** sul token:
  1. Firma valida.
  2. Algoritmo atteso, da una lista consentita: rifiutare `alg: none` ed evitare la confusione RS256/HS256 (attacco noto).
  3. `iss` corretto.
  4. `aud` uguale al proprio servizio.
  5. `exp`/`nbf` validi.

```mermaid
sequenceDiagram
  participant IdP as Identity Provider
  participant BE as Backend MIT
  participant C as Client
  BE->>IdP: (una tantum) GET JWKS → chiavi pubbliche in cache
  IdP->>C: JWT firmato con chiave privata
  C->>BE: richiesta API + JWT
  BE->>BE: verifica firma (kid → chiave pubblica), alg, iss, aud, exp
  BE-->>C: risposta (nessuna chiamata all'IdP)
```

### 3. E se il token viene rubato?
Il JWT è un **bearer token**: chi lo possiede lo usa. Le contromisure si combinano:

| Contromisura | Come funziona |
|---|---|
| **Durata breve** | Access token di 5-15 minuti più un **refresh token**: ruotato a ogni uso, conservato lato server, revocabile |
| **Canale protetto** | TLS sempre: il token non deve mai viaggiare in chiaro |
| **Storage sicuro** | Non in `localStorage` (leggibile con XSS). Meglio cookie `HttpOnly; Secure; SameSite` o pattern **BFF** (Backend-for-Frontend), in cui il token resta sul server |
| **Token legati al mittente** | **DPoP** (RFC 9449) o token legati al certificato **mTLS** (RFC 8705): un token rubato non basta senza la chiave del client |
| **Revoca** | Denylist sul `jti`, o **introspection** (RFC 7662) per le operazioni critiche |
| **Monitoraggio** | Rilevamento di anomalie nei log (es. stesso token usato da IP o Paesi diversi) |

### 4. Trade-off da nominare
Il JWT è stateless e quindi scala bene, ma **non si può revocare all'istante**. Più controlli centralizzati si aggiungono (introspection, denylist), più si recupera la revocabilità e si perde la scalabilità. Il compromesso classico: token brevi più refresh token revocabili.

### 📚 Ripasso consigliato
- [`MIT/studio/01_ingegneria_software_devops.md`](../studio/01_ingegneria_software_devops.md) — JWT, OAuth.
- [`MIT/studio/07_cybersecurity_crittografia.md`](../studio/07_cybersecurity_crittografia.md) — firma digitale, crittografia asimmetrica, PKI.

---

## ➡️ Domanda successiva (da preparare)
> *"Il MIT vuole installare sensori IoT su circa 500 ponti e viadotti per il monitoraggio strutturale (vibrazioni, deformazioni, temperatura). Descriva l'architettura dal sensore fino al sistema centrale, i protocolli di comunicazione che sceglierebbe, e i principali rischi di sicurezza dei dispositivi IoT con le relative contromisure."*
