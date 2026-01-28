# SitePhoto - App Organizzazione Foto Cantieri

## Overview
App per organizzare le foto dei sopralluoghi nei cantieri di costruzione, con focus su design minimal e funzionalità collaborative.

## Stato Attuale
- ✅ App React + Express funzionante
- ✅ Gestione progetti di costruzione 
- ✅ Upload e organizzazione foto per categoria
- ✅ Galleria con filtri
- ✅ Statistiche progetti
- ✅ Design responsive con navigazione mobile
- ✅ Design minimal e professionale implementato
- ✅ Sistema commenti completo sulle foto
- ✅ Sistema condivisione progetti con link sicuri
- ✅ Modalità visualizzazione foto con commenti in sidebar
- ✅ API complete per commenti e condivisioni
- ✅ Immagini di copertina per progetti con upload dedicato
- ✅ Sistema internazionalizzazione (i18n) con supporto italiano, inglese, francese
- ✅ Sistema modelli 3D BIM completo (IFC e RVT)
- ✅ Categorizzazione modelli 3D per cliente, luogo e tipo commessa
- ✅ Filtri avanzati per organizzazione modelli 3D

## Funzionalità Implementate
- ✅ Palette colori minimal (blu professionale + arancione cantiere)
- ✅ Commenti con autore, timestamp e possibilità di eliminazione
- ✅ Condivisione progetti con token sicuri, livelli accesso e scadenza
- ✅ Pagina pubblica per progetti condivisi
- ✅ Modal foto migliorato con layout 2/3 immagine + 1/3 commenti
- ✅ Cards progetti con design moderno e menu azioni
- ✅ Immagini di copertina progetti con anteprima e upload ottimizzato
- ✅ Middleware Express per servizio file statici configurato
- ✅ Sistema multilingue con selettore nell'header e traduzione completa
- ✅ Supporto italiano (predefinito), inglese e francese
- ✅ Persistenza preferenza lingua con localStorage
- ✅ Traduzione dinamica di tutte le pagine principali
- ✅ Visualizzazione e navigazione modelli 3D BIM (IFC.js + Three.js)
- ✅ Upload file .ifc e .rvt fino a 500MB
- ✅ Categorizzazione modelli per: Cliente, Luogo, Tipo Commessa
- ✅ Sistema filtri avanzato per organizzazione modelli 3D
- ✅ Pagina Models con statistiche e gestione completa
- ✅ Integrazione modelli 3D nella navigazione principale
- ✅ Modifica progetti esistenti con ProjectModal in edit mode
- ✅ Modifica foto (categoria e progetto associato) con PhotoModal edit mode
- ✅ Selezione foto esistenti come copertina progetti

## User Preferences
- Linguaggio: Italiano
- Design: Minimal e professionale
- Focus: Collaborazione e condivisione per cantieri

## Recent Changes
- 09/01/2025: Creata app base con gestione progetti e foto
- 09/01/2025: Richieste nuove funzionalità: design minimal, commenti, condivisione
- 09/01/2025: Implementato completamente design minimal con palette colori professionali
- 09/01/2025: Aggiunto sistema commenti completo con CommentSection component
- 09/01/2025: Implementato sistema condivisione progetti con ShareModal e pagina pubblica
- 09/01/2025: API routes complete per commenti e condivisioni con validazione
- 09/01/2025: Migliorato PhotoModal con layout sidebar per commenti
- 09/01/2025: Header minimal tradotto in italiano e design modernizzato
- 29/07/2025: Aggiunto campo coverImagePath allo schema progetti
- 29/07/2025: Implementato upload immagini di copertina con API /api/projects/upload-cover
- 29/07/2025: Risolto servizio file statici con middleware Express per /uploads
- 29/07/2025: Aggiornato ProjectModal con anteprima e gestione immagine di copertina
- 29/07/2025: Card progetti ora visualizzano copertina o icona default
- 29/09/2025: Implementato sistema internazionalizzazione completo
- 29/09/2025: Creato LanguageContext e hook useLanguage per gestione stato
- 29/09/2025: Aggiunti file traduzioni per italiano, inglese e francese
- 29/09/2025: Integrato selettore lingua nell'header con persistenza localStorage
- 29/09/2025: Tradotte tutte le pagine principali (progetti, galleria, upload)
- 29/09/2025: Testato e verificato funzionamento cambio lingua end-to-end
- 29/09/2025: Implementato sistema modelli 3D BIM completo
- 29/09/2025: Aggiunto schema database per models con campi categorizzazione
- 29/09/2025: Creato componente ModelViewer con IFC.js e Three.js
- 29/09/2025: Implementata pagina Models con upload e gestione modelli
- 29/09/2025: Aggiunta categorizzazione modelli per cliente, luogo e tipo commessa
- 29/09/2025: Implementati filtri avanzati per organizzazione modelli 3D
- 29/09/2025: Estese API routes con supporto filtri e nuovi campi
- 29/09/2025: Completate traduzioni per funzionalità modelli 3D (IT/EN/FR)
- 29/09/2025: Testato e verificato sistema categorizzazione modelli 3D
- 30/09/2025: Implementata modifica progetti esistenti tramite ProjectModal
- 30/09/2025: Aggiunto endpoint PUT /api/photos/:id per modifica foto
- 30/09/2025: Implementata modifica foto (categoria e progetto) in PhotoModal
- 30/09/2025: Aggiunta funzionalità "Imposta come Copertina" per foto esistenti
- 30/09/2025: Fix bug: copertina ora usa projectId corretto dopo modifica progetto foto
- 30/09/2025: Aggiunte traduzioni "editProject" in italiano, inglese e francese
- 30/09/2025: Testato end-to-end sistema modifica con Playwright (successo)
- 30/09/2025: Fix bug upload modelli IFC: allineato nome campo da 'model' a 'file' tra frontend e backend
- 30/09/2025: Fix bug ModelDetails: aggiunto fallback per sourceType.toUpperCase() quando undefined
- 30/09/2025: Verificato funzionamento upload IFC con test end-to-end (201 success)
- 30/09/2025: Fix bug caricamento WASM: configurato Express per servire file .wasm con MIME type corretto
- 30/09/2025: Risolto errore WebAssembly con middleware application/wasm posizionato all'inizio dello stack
- 30/09/2025: Copiati file WASM di web-ifc in public/wasm/ e configurato IFC.js per cercarli lì
- 30/09/2025: Aggiunto middleware Express per servire /wasm/ staticamente
- 30/09/2025: Configurato SetWasmPath('/wasm/') in ModelViewer per caricamento corretto file WASM
- 30/09/2025: Fix chiamate apiRequest in ModelDetails: corretta signature (method, url, data)
- 30/09/2025: Fix rilevamento file IFC: aggiunto controllo case-insensitive e fallback su estensione file
- 30/09/2025: Fix bug critico ModelDetails: corretto queryKey da array ['/api/models', id] a stringa `/api/models/${id}`
- 30/09/2025: Fix eliminazione modelli: corretta sintassi apiRequest in Models.tsx
- 30/09/2025: Corretti tutti i queryKey e invalidateQueries per usare URL completi invece di array
- 30/09/2025: Implementato caricamento geometria reale modelli IFC con web-ifc API
- 30/09/2025: Rimosso cubo placeholder e implementato parsing completo geometria IFC con GetFlatMesh
- 30/09/2025: Corretto uso API web-ifc: size() come funzione, iterazione con Vector.get(i)
- 30/09/2025: Completata verifica end-to-end di tutte le funzionalità con Playwright
- 30/09/2025: Implementata funzionalità eliminazione progetto con conferma (AlertDialog)
- 30/09/2025: Corretto bug internazionalizzazione ProjectModal: aggiunto useLanguage e traduzioni complete IT/EN/FR
- 30/09/2025: Aggiunta sezione projectModal con ~15 nuove chiavi di traduzione in tutti i file locales
- 30/09/2025: Migliorati messaggi toast per eliminazione progetto (deleteSuccess, deleteFailed)
- 30/09/2025: Verificate tutte le funzionalità: progetti, foto, galleria, commenti, condivisione, i18n, modelli 3D, statistiche
- 11/11/2025: Implementato supporto modelli 3D indipendenti (senza progetto associato)
- 11/11/2025: Schema: reso projectId nullable in models table, sincronizzato con db:push
- 11/11/2025: Backend: validazione condizionale projectId in /api/models/upload
- 11/11/2025: Frontend: select progetto opzionale, badge "Indipendente", filtro checkbox
- 11/11/2025: Fix bug critico: FormData ora omette projectId se non selezionato (evita invio "undefined")
- 11/11/2025: Migliorata toolbar navigazione 3D nel ModelViewer con sezioni organizzate
- 11/11/2025: Aggiunti hint visuali controlli: "Trascina per ruotare", "Scroll per zoom"
- 11/11/2025: Pulsanti con label testuali: Navigazione (Reset, Projection), Misurazione, Vista
- 11/11/2025: Traduzioni complete IT/EN/FR per modelli indipendenti e controlli 3D
- 11/11/2025: Test end-to-end verificato funzionalità modelli indipendenti (upload, filtri, badge)