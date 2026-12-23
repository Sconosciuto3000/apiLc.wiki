# Introduzione
**apiLowCost** è un servizio di generazione immagini, musica e video (con audio) con IA ad un prezzo basso.

**Tariffe**:
- < 1'000 foto: 0.01$ a foto
- 1'000 foto 4k: 5$
- 2'500 foto 4k: 10$
- 5'000 foto 4k: 15$
- 1 min di video: 1$

**Tempo**:

  L'API per generare una singola immagine impiega circa 3 secondi, mentre per generare un video di 5 secondi impiega 1-2 minuti.

# Istruzioni

## Generazione immagini
Come prompt usare frasi lunghe e complesse. Per generare più immagini, ogni prompt deve essere concluso andando a capo.

## Generazione video
Per generare un video IA, il prompt deve seguire i seguenti requesiti:
1. Non utilizzare punti, punti esclamativi o punti di domando nel prompt.
2. Per chiudere una frase bisogna andare a capo. Ogni frase vale 5 secondi del risultato finale.
3. Per ogni frase bisogna ripetere il/i soggetto/i per assicurarsi che il modello non faccia errori nella generazioni di volti o personaggi.
4. Le frasi devono contenere più dettagli possibili: maggiori sono i dettagli, maggiore precisione avranno i video.

## Generazione Musica
1. Per dividere lo stile dal corpo delle canzoni usare 3 hashtag (`###`).
> Esempio:
> 
> `### Rock, Upbeat`
>
> `### [Intro]`
>
> ...

# API per Developer

## Introduzione

apiLc può essere utilizzato anche da sviluppatori (web, software, ...) tramite la nostra API pubblica.

## Creazione dell'account

Windows (PowerShell): `curl.exe -X POST https://api.apilc.ch/v1/create_account`
macOS o Linux: `curl -X POST https://api.apilc.ch/v1/create_account`

Il comando restituirà un output simile a `{"status": "ok", "details": {"account_id": "...", "account_token": "..."}}`

**IMPORTANTE!** Salvate l'ID e il token per evitare di perdere l'accesso all'account

## Ricarica fondi

Windows (PowerShell): `curl.exe -X POST https://api.apilc.ch/top-up -H "Content-Type: application/json" -d '{"account_id": "(il_tuo_account_id)", "account_token": "(il_tuo_account_token)'", "amount": "(soldi_da_caricare)"}'`

macOS o Linux: `curl -X POST https://api.apilc.ch/v1/top-up -H "Content-Type: application/json" -d '{"account_id": "(il_tuo_account_id)", "account_token": "(il_tuo_account_token)'", "amount": "(soldi_da_caricare)"}'`

Il comando può restituire diversi output:
* `{"status": "ok", "url": "(url_al_pagamento)"}`
* `{"status": "error", "details": {"error": "..."}`

## Generazione contenuti

Windows (PowerShell): `curl.exe -X POST https://api.apilc.ch/v1/generate -H "Content-Type: application/json" -d '{"account_id": "(il_tuo_account_id)", "account_token": "(il_tuo_account_token)", "type": "(img, video o music)", "prompt": "(il_tuo_prompt)", "quantity": "(1 per una singola immagine, 2 per più immagini (vedi le istruzioni))", "over_10s": "(true o false, solo per i video)"}'`

macOS o Linux: `curl -X POST https://api.apilc.ch/v1/generate -H "Content-Type: application/json" -d '{"account_id": "(il_tuo_account_id)", "account_token": "(il_tuo_account_token)", "type": "(img, video o music)", "prompt": "(il_tuo_prompt)", "quantity": "(1 per una singola immagine, 2 per più immagini (vedi le istruzioni))", "over_10s": "(true o false, solo per i video)"}'`

Il comando può restituire diversi output:
* `{"status": "ok", "details": {"order": "(order_nr)"}}`
* `{"status": "error", "details": {"error": "Insufficient funds"}}`
* `{"status": "error", "details": {"error": "Invalid Password"}}`
* `{"status": "error", "details": {"error": "Account does not exist"}}`

## Download

Windows (PowerShell): `curl.exe -X POST https://api.apilc.ch/v1/download -H "Content-Type: application/json" -d '{"account_id": "(il_tuo_account_id)", "account_token": "(il_tuo_account_token)", "order": "(all o numero d'ordine, in formato str)"}'`

macOS o Linux: `curl -X POST https://api.apilc.ch/v1/download -H "Content-Type: application/json" -d '{"account_id": "(il_tuo_account_id)", "account_token": "(il_tuo_account_token)", "order": "(all o numero d'ordine, in formato str)"}'`

Il comando può restituire diversi output:
* `{"status": "ok", "details": {"redirect": "(link_al_download)"}}`
* `{"status": "wait", "details": {"error": "wait"}}`
* `{"status": "error", "details": {"error": "Invalid Token"}}`
* `{"status": "error", "details": {"error": "Invalid order"}}`
* `{"status": "ok", "details": {"orders_ok": "(ordini_pronti)", "wait_orders": "(ordini_non_pronti)"}}`
* `{"status": "error", "details": {"error": "Invalid Password"}}`
* `{"status": "error", "details": {"error": "Account does not exist"}}`

**IMPORTANTE!** Per scaricare il file bisogna OBBLIGATORIAMENTE eseguire la richiesta POST all'endpoint di download per sbloccare i file.

# Modelli utilizzati

## Generazione immagini
Krea-2-Turbo + upscaler 4k RealESRGAN_x4plus

## Generazione video
LTX-2.5
