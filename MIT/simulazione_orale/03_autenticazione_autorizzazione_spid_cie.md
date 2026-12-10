# Simulazione Orale #3: Autenticazione, Autorizzazione e Identità Digitale Nazionale

*Domanda interdisciplinare (M01 Ingegneria del software, M07 Cybersecurity, M10 Normativa amministrazione digitale) — sessione di simulazione interattiva dell'11/12/2026.*

## 📝 Domanda della Commissione
> *"Il MIT deve mettere online un servizio con cui i cittadini consultano le proprie pratiche di immatricolazione. Ci spieghi la differenza tra autenticazione e autorizzazione e come gestirebbe l'accesso: quali protocolli e standard, quale integrazione con l'identità digitale nazionale, con quali garanzie di sicurezza?"*

---

## 🗣️ Risposta data in simulazione
> La differenza tra autenticazione è il riconoscere chi sono, l'autorizzazione è il cosa faccio. Un protocollo che viene spesso citato è il mTLS dove tramite lo scambio di chiavi crittografiche si ha l'autenticazione di tutti e due gli attori del servizio richiesto. Con OAuth invece si è in grado di dire cosa può fare l'attore. In merito all'identità nazionale si utilizza la ... *(risposta interrotta)*

## 📊 Valutazione: ~17/30 (sotto soglia 21)

### ✅ Cosa va bene
- Definizione corretta: autenticazione = *chi sei*, autorizzazione = *cosa puoi fare*. All'orale aggiungere anche l'**identificazione** (dichiarare un'identità): la sequenza classica è identificazione → autenticazione → autorizzazione, più l'audit (modello **AAA**).

### ❌ Cosa va corretto
1. **mTLS non è la soluzione per il cittadino.** mTLS autentica **macchine** (server/servizi che si scambiano dati, con certificati X.509 da entrambe le parti). Il cittadino col browser non ha un certificato client. Va citato nel posto giusto: tra il backend MIT e gli altri enti (PDND/ModI) o tra i microservizi interni (Zero Trust).
   - Imprecisione da evitare: mTLS non è uno "scambio di chiavi", ma la **verifica reciproca dei certificati** durante l'handshake TLS. Lo scambio delle chiavi di sessione (ECDHE) avviene anche nel TLS normale.
2. **OAuth 2.0 è un framework di autorizzazione delegata**: rilascia *access token* con *scope* limitati. **Non autentica l'utente.** Per autenticare si usa **OpenID Connect (OIDC)**, che aggiunge sopra OAuth un *ID Token* (JWT) con l'identità dell'utente. Confusione che il Presidente (profilo metodi formali) coglierebbe subito.
3. **Manca tutta la parte sull'identità digitale nazionale**: è il punto più "PA" della domanda.

---

## 🏆 La Risposta da 28-30

### 1. Autenticazione — identità digitale nazionale (M10, M11)
- **SPID e CIE** sono previsti dall'**art. 64 del CAD**. Dal **28/02/2021** (DL 76/2020, "Semplificazioni") sono gli strumenti per accedere ai servizi online della PA, insieme alla CNS.
- **Protocolli:** SAML 2.0 (storico) e **OpenID Connect** (regole tecniche AgID: SPID/CIE OIDC Federation).
- **Livelli di garanzia SPID:**

  | Livello | Meccanismo | Equivalente eIDAS |
  |---|---|---|
  | L1 | password | *low* |
  | L2 | secondo fattore (OTP / app) | *substantial* |
  | L3 | dispositivo fisico (smart card / hardware) | *high* |

  Per pratiche con dati personali scegliere almeno **L2**, motivandolo con l'analisi del rischio (art. 32 GDPR).
- **Accesso transfrontaliero:** nodo **eIDAS** per i cittadini UE. In prospettiva **Reg. (UE) 2024/1183 (eIDAS 2)** con l'**EUDI Wallet** e, in Italia, l'IT-Wallet.

### 2. Flusso tecnico
- **Authorization Code Flow con PKCE**: il portale MIT fa da *Relying Party*, l'Identity Provider SPID/CIE autentica l'utente e restituisce un ID Token da cui si ricava il codice fiscale.

### 3. Autorizzazione
- Ruoli (**RBAC**) o attributi (**ABAC**), secondo il principio del **minimo privilegio**.
- Punto chiave: il cittadino deve vedere **solo le proprie pratiche**. Ogni richiesta va controllata confrontando il codice fiscale del token con il titolare della pratica → previene la **BOLA/IDOR** (prima voce della OWASP API Security Top 10).

### 4. Garanzie di sicurezza
- **TLS 1.2/1.3** e HSTS.
- Token a vita breve e logout effettivo.
- **mTLS + PDND/ModI** verso altri enti (es. ACI/PRA).
- Log di audit degli accessi.
- Riferimenti: GDPR art. 25 (privacy by design) e art. 32 (sicurezza del trattamento), Linee guida AgID.

```mermaid
sequenceDiagram
  Cittadino->>Portale MIT: accede
  Portale MIT->>IdP SPID/CIE: Authorization Request (OIDC + PKCE)
  IdP SPID/CIE->>Cittadino: credenziali + 2° fattore (L2)
  IdP SPID/CIE->>Portale MIT: code → ID Token (CF) + Access Token
  Portale MIT->>Backend: API con token (verifica CF = titolare pratica)
  Backend->>ACI/PRA: via PDND, mTLS (ModI)
```

### 5. Trade-off da nominare
- Un livello SPID più alto aumenta la sicurezza ma riduce l'usabilità e quindi l'adozione.
- Integrare un IdP esterno evita di gestire password in casa, ma crea dipendenza da un servizio terzo.

### 📚 Ripasso consigliato
- [`MIT/studio/10_normativa_amministrazione_digitale.md`](../studio/10_normativa_amministrazione_digitale.md) — CAD art. 64, eIDAS.
- [`MIT/studio/07_cybersecurity_crittografia.md`](../studio/07_cybersecurity_crittografia.md) — TLS, PKI.
- [`MIT/studio/01_ingegneria_software_devops.md`](../studio/01_ingegneria_software_devops.md) — JWT, OAuth.

---

## ➡️ Domanda di approfondimento (da preparare)
> *"Lei ha citato il JWT. Com'è fatto e come fa il backend a fidarsi di un token senza interrogare ogni volta l'Identity Provider? E se il token viene rubato?"*
