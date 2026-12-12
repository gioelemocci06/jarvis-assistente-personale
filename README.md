# J.A.R.V.I.S.

Assistente personale in italiano ispirato a Iron Man. Si usa scrivendo o parlando, dal computer o dal tablet, con un'interfaccia futuristica e una testa 3D.

## Conversazione e voce
- Chat con risposte che arrivano in diretta
- Attivazione vocale con "Hey Jarvis"
- Voci italiane naturali, con velocità, tono e volume regolabili
- Si può interrompere in qualsiasi momento ("basta", "stop" o tasto Esc)
- Passa a un altro modello AI quando finisce una quota gratuita
- Modello locale facoltativo di riserva, tramite Ollama

## Memoria e informazioni
- Ricorda ciò che gli dici; i ricordi si possono correggere o cancellare
- Ricerca web con fonti, date e livello di affidabilità
- Notizie dall'Italia, dal mondo, dalla Sardegna e dalla tua zona
- Meteo aggiornato

## Studio e produttività
- Lettura e ricerca in PDF, Word, Excel e CSV
- Matematica con passaggi e verifica: equazioni, derivate, integrali, limiti
- Timer, sveglie, appuntamenti e notifiche sul telefono

## Versione tablet
Il tablet diventa lo schermo di Jarvis: interfaccia HUD, voce, video e musica.

### YouTube
- Cerca e avvia i video a voce ("cerca su YouTube...")
- Riproduce musica con copertina, titolo e artista
- Gestisce una coda di brani e offre il link a YouTube Music
- Se un video non si può incorporare, passa al successivo

### TikTok
- Video cercati per argomento o autore, con il player ufficiale
- Comandi: avanti, indietro, pausa, audio e schermo intero
- Autopilota manuale, automatico o intelligente
- La modalità intelligente impara dai video che guardi o salti
- Preferiti salvati in Jarvis
- Non mette like, non commenta e non accede al tuo feed "Per te"

### Musica
- File musicali del computer e playlist personali
- Ricerche e brani apribili in Spotify

## Controllo del PC fisso
- Apre e chiude programmi e siti, gestisce volume e finestre
- Mostra CPU, RAM, scheda video, dischi e rete
- Avvia controlli e scansioni di Microsoft Defender
- Cerca aggiornamenti di Windows, driver e programmi
- Pulisce i file inutili, chiedendo sempre conferma

## Requisiti
- Windows e uv
- Almeno una chiave API gratuita, per esempio Groq
- Tailscale per usare tablet e PC fisso
- Facoltativi: Ollama e Gotify

## Installazione
1. Scarica il progetto.
2. Inserisci la tua chiave in `config.txt`.
3. Avvia `Avvia Jarvis.bat`.
4. Apri http://localhost:5000.

## Collegare il tablet
1. Installa Tailscale su computer e tablet, con lo stesso account.
2. Configura Tailscale Serve verso la porta 5000.
3. Apri sul tablet l'indirizzo https del computer.

Il computer deve restare acceso con Jarvis avviato.

## Privacy e stato del progetto
Progetto personale in sviluppo: alcune funzioni vanno ancora collaudate. Le richieste possono essere inviate a servizi AI esterni. Non esporre Jarvis su internet.
