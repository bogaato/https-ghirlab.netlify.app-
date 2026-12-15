# Changelog GhirLab

## [v1.4.8] - 2026-12-15
### Fix immagini sezione Lavori: rinominati file per risolvere problemi caricamento
- **Problema**: 14 file immagine in `immagini/` avevano spazi nei nomi (es. `skadis (1).jpg`, `logo ps5  (1).jpg`) → browser non caricavano correttamente in locale o su alcuni server
- **Fix**: rinominati tutti i 14 file sostituendo spazi con trattini (es. `skadis-1.jpg`, `logo-ps5-1.jpg`, `supporto-apple-watch-1.jpg`, `supporto-controller-1.jpg`, `controller-ps5-1.jpg`, `gattino-poligonale.jpg`, `addobbo-personalizzato-natale.jpg`, `porta-scotch.jpg`)
- Aggiornati tutti i riferimenti `src` in `index.html` (sezione `#lavori-grid`) con i nuovi nomi
- File interessati: SKADIS (2), Apple Watch (2), Porta controller (2), Logo PS5 (2), Addobbo Natale, Grip controller PS5 (2), Gattini poligonali (2), Porta scotch

## [v1.4.7] - 2026-12-15
### Link menu e navigazione: ancore locali invece di URL assoluti
- Tutti i link del menu ("Come funziona", "Materiali", "Lavori", "Chi sono", "Richiedi una stima") ora usano ancore locali (#come-funziona, #materiali, #lavori, #chi-sono, #richiedi) invece di puntare a https://ghirlab.ghirlab059.workers.dev/
- Stessa modifica applicata a: logo home, CTA hero, card opzioni, link pagine legali, footer, banner cookie
- Il sito ora funziona correttamente in locale senza redirezionare al sito online

### Modulo "Richiedi una stima": rimosso input file, aggiunto campo link
- Rimosso `<input type="file">` per allegato file 3D (causava errori su piano Web3Forms Pro)
- Aggiunto campo testo facoltativo "Link al file 3D (es. Google Drive, WeTransfer, Dropbox, MakerWorld)" con hint per file pesanti o più file
- Validazione aggiornata: ora controlla presenza del link invece dei file
- Invio semplificato: solo POST fetch verso `https://api.web3forms.com/submit` con FormData (campi testo, niente file)
- Rimosso controllo size 10 MB e logica gestione file dal JavaScript

## [v1.4.6] - 2026-12-15
### Sezione "Chi sono" completamente riscritta
- Testo nuovo che racconta l'identità di GhirLab: né cameretta, né azienda strutturata
- Focus su lavoro su commissione, personalizzazione massima, rapporto diretto
- Legame con Modena, la Ghirlandina, la Motor Valley e la tradizione manifatturiera
- Garanzia di qualità artigianale su ogni pezzo

### Aggiunti 2 nuovi progetti in Lavori (in cima alla galleria)
- **Accessori per SKADIS IKEA**: supporti utensili, mensole, ganci e organizer su misura per pannello SKADIS (2 foto)
- **Supporto caricatore Apple Watch**: base da comodino con passaggio cavo integrato, PLA Silk (2 foto)

### Fix tecnico
- Corretto `data-page="chi-sono"` (virgolette smart → normali) per fix routing pagina

## [v1.4.5] - 2026-12-15
### Aggiunti due nuovi progetti in Lavori
- **Porta controller PS5**: supporto da tavolo per controller DualSense, PETG, design compatto e stabile (2 foto)
- **Logo PS5 per console**: logo PlayStation 5 da applicare sulla console, PLA Silk, finitura lucida (2 foto)
- Progetti ora in ordine cronologico inverso (più recenti in alto)

## [v1.4.4] - 2026-12-14
### Migrazione da FormSubmit a Web3Forms
- **Nuovo endpoint**: `https://api.web3forms.com/submit` con `access_key: 4e77d823-8ef8-477b-8efa-423f9160fe08`
- **Unico invio fetch POST con FormData**: funziona identico sia senza file che con file allegati (niente più iframe, niente più doppio percorso)
- **Timeout 15s** con `AbortController` per entrambi i casi
- **Risposta JSON standard**: `{success: true, message: "..."}` / `{success: false, message: "..."}` → messaggio `data.message` mostrato direttamente in pagina
- **Pulsante sempre sbloccato** in `finally`
- **Rimossi**: `submitViaIframe()`, campi FormSubmit (`_subject`, `_captcha`, `_template`, `_next`, `formAlias`, `mail` decode), logica doppia AJAX/iframe

## [v1.4.3] - 2026-12-14
### Fix critico invio modulo (email non arrivavano)
- **Causa**: uso errato di `_next` puntato a FormSubmit stesso (causa loop/errore 400), iframe risolveva troppo presto senza verificare invio reale
- **Fix senza file**: rimosso `_next` errato, endpoint `/ajax/` pulito, timeout 15s
- **Fix con file**: iframe ora aspetta `onload` completo e **verifica risposta** (cerca error/failed/errore/403/500 in text+HTML), timeout 20s
- **Niente risoluzione anticipata**: l'iframe risolve solo dopo aver confermato che il server ha risposto senza errori
- **Campo `_next` rimosso**: serviva solo per redirect utente post-invio, non per AJAX/iframe

## [v1.4.2] - 2026-12-14
### Ottimizzazione velocità invio modulo (eliminati ritardi inutili)
- **Problema**: conferma troppo lenta (iframe aspettava onload completo 30s, fetch senza timeout)
- **Fix senza file**: `AbortController` + timeout **10s**, `keepalive: true`, `_next` per evitare pagina conferma
- **Fix con file**: iframe risolve dopo **1.5s** (non 30s) + safety timeout **8s** → feedback immediato "Richiesta partita", email parte in background
- **Campo `_next`** aggiunto in entrambi i percorsi per saltare pagina di conferma FormSubmit
- **Feedback visivo rapido**: testo pulsante cambia "Invio in corso…" → "Invio…" / "Richiesta partita, controllo…"
- **Gestione AbortError** per timeout fetch

## [v1.4.1] - 2026-12-14
### Fix robusto invio modulo (risposta server 200 ma non completava)
- **Problema**: endpoint `/ajax/` rispondeva 200 OK ma con HTML/text invece di JSON valido → `r.json()` falliva o `d.success` non trovato → modulo bloccato
- **Soluzione**: leggi **sempre come `text`**, prova `JSON.parse()`, fallback su raw text. Successo se: HTTP ok E (`success===true` O testo contiene "success/inviato/grazie/received")
- **Messaggi errore reali**: estrae `message/error/raw` dalla risposta grezza (fino a 300 char) invece di generico
- **Iframe file**: migliorato parsing risposta (cerca error/failed/errore/invalid/captcha/blocked in text+HTML), timeout 30s, cleanup garantito
- **Pulsante sempre sbloccato**: `finally` garantito in entrambi i percorsi

## [v1.4.0] - 2026-12-14
### Fix invio modulo "Richiedi una stima"
- **Problema**: invio con file allegati usava `fetch` con `mode: 'no-cors'` che impedisce lettura risposta server → impossibile sapere se successo/errore
- **Soluzione**: invio con file via **iframe nascosto** (FormSubmit non supporta AJAX con file), invio senza file via endpoint `/ajax/` JSON (già funzionante)
- **Migliorato**: messaggi errore dettagliati mostrano errore reale dal server invece di generico "Qualcosa non ha funzionato"

### Pagina Lavori
- Titolo: "Lavori recenti" → **"Ecco alcuni progetti"** (giallo)
- Sottotitolo aggiornato per non far sembrare pochi progetti
- Immagini formato **1:1** (aspect-ratio)
- **Hover desktop**: swap foto su progetti con 2+ immagini
- **Swipe mobile**: touch left/right per cambiare foto (solo progetti multi-foto)
- Progetti mostrati: Addobbo Natale, Grip controller PS5 (2 foto), Gattini poligonali (2 foto), Porta scotch
- Testo Grip controller corretto: "Ricambio per impugnatura rotta o personalizzazione estetica"

### Pagina Materiali
- Titolo "Materiali e colori, senza paroloni" in giallo
- Intro semplificata su stampa FDM e finitura
- 6 materiali: PLA, PETG, TPU, PLA-CF, ABS/ASA, Nylon/PA-CF (rimossi PC/PC-CF)
- Varianti per ogni materiale (es. PLA Silk, Matte, Metallico, Tough, High Speed, Wood/Stone)

### Pagina Come funziona
- Titoli "Come funziona, in tre passaggi" e "Cosa mi serve da te" in giallo

### Hero video
- Background fallback `hero-poster.jpg` via CSS per mobile (autoplay spesso bloccato)

### Configurazione
- `CONFIG.formAlias` = `'c1297d31822645ff94fb126f1589b6c1'`
- Rimossi hook git automatici (`.claude/settings.json` → `hooks: {}`)
- `CLAUDE.md`: regole no git auto, backup in `GhirLab Backup`, changelog aggiornato

---

## [v1.3.0] - 2026-12-14
### Primo commit: sito GhirLab
- Home, Come funziona, Materiali, Lavori, Chi sono, Richiedi, Privacy, Cookie, Termini, Spedizioni, Resi
- Percorso guidato 4 step per richiesta stima
- FormSubmit per invio email
- Video hero + animazioni
- Responsive mobile-first