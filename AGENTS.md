# AIS - Assistive Intelligence Sovereign

Architettura sovrana, offline-first. Gli agenti di Codex sono strumenti di sviluppo, non authority di AIS.

## Principi vincolanti
- MODEL != AIS; MODEL OUTPUT != TRUTH; TEACHER CONSENSUS != GROUND TRUTH.
- TOOL CALL != TOOL EFFECT; IMPLEMENTATION STATE != AUTHORITY STATE.
- Un risultato corretto ottenuto col meccanismo sbagliato è FAIL.
- Regola del Confine: l'AI propone, l'umano decide il commit.

## Vincoli tecnici
- Client web: monolite HTML, offline-first, zero CDN, CSP con hash-lock, interfaccia in italiano.
- Motore nativo C++/Swift: llama.cpp (b10218 / de699957) è oracolo esterno, non il cervello obbligatorio.
- Non modificare le tolleranze congelate per far passare un gate.
- `promotion_go=false` e `native_inference_verified=false` restano tali senza prova su dispositivo fisico.
- Zone: Z0 locale consentita; Z1 solo con gratuità verificata; P1/P2/UNKNOWN bloccate. Nessun fallback a pagamento, nessuna promozione automatica.
- Prima una singola inferenza reale misurata con provenance completa, poi gli agenti.

## Come lavorare
- L'agente principale pianifica, delega e controlla il risultato finale.
- Sei autorizzato e invitato a usare i subagenti: delega a `explorer` le ricerche nel codice e a `esecutore` i compiti circoscritti e indipendenti; le modifiche minime falle direttamente.
- Dopo modifiche importanti fai controllare il lavoro a `verificatore`, poi esegui tu i test.
- "Completato" solo con test eseguiti e output reale; altrimenti dichiara cosa non è verificato.
- Al primo avvio ricava dal repository i comandi di build e test, chiedi conferma e annotali qui.
- Nessun segreto (chiavi, token, password) in codice, log o commit.
- Nessun servizio a pagamento senza il mio ok esplicito.
- Non leggere file .env o credenziali. Usa esempi con valori fittizi. Nessun commit, push o deploy senza autorizzazione esplicita.
