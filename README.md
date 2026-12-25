# J.A.R.V.I.S.

Un assistente vocale personale in italiano. Gira su un tuo computer Windows e si usa da tablet, telefono e PC.

Risponde a voce, tiene agenda e timer, cerca sul web, legge i tuoi documenti e le email, comanda il PC. Usa servizi con piano gratuito e tiene i tuoi dati sul tuo computer.

> Progetto amatoriale e indipendente, non affiliato né approvato da Marvel o Disney. Il nome è un omaggio. 

![Jarvis su tablet](docs/schermata-tablet.jpg)

| PC | Telefono |
|---|---|
| ![Centrale di controllo del PC](docs/schermata-pc.jpg) | ![Jarvis sul telefono](docs/schermata-telefono.jpg) |

*Schermate con dati inventati.*

## Indice

1. [Cosa sa fare](#cosa-sa-fare)
2. [Come è fatto](#come-è-fatto)
3. [Cosa serve](#cosa-serve)
4. [Installazione sul server](#installazione-sul-server)
5. [Chiavi gratuite per l'intelligenza artificiale](#chiavi-gratuite-per-lintelligenza-artificiale)
6. [Usarlo da telefono e tablet](#usarlo-da-telefono-e-tablet)
7. [Collegare il PC fisso](#collegare-il-pc-fisso)
8. [Funzioni facoltative](#funzioni-facoltative)
9. [Come si usa: frasi di esempio](#come-si-usa-frasi-di-esempio)
10. [Configurazione](#configurazione)
11. [Privacy e sicurezza](#privacy-e-sicurezza)
12. [Aggiornare, salvare, ripristinare](#aggiornare-salvare-ripristinare)
13. [Se qualcosa non funziona](#se-qualcosa-non-funziona)
14. [Per chi sviluppa](#per-chi-sviluppa)
15. [Limiti, crediti e licenza](#limiti-noti)

## Cosa sa fare

- **Parlare**: si attiva con «Hey Jarvis», risponde con una voce naturale e un volto 3D che muove le labbra. Si può interrompere in ogni momento.
- **Rispondere**: usa Groq, Gemini e Cloudflare. Se un servizio è al limite passa al successivo.
- **Lavorare senza internet**: con [Ollama](https://ollama.com) c'è una modalità Locale che non manda nulla ai servizi AI.
- **Organizzare**: timer, sveglie, agenda, promemoria, notifiche sul telefono.
- **Informare**: ricerche con fonti, notizie, meteo, calcio, cinema, ricerche approfondite con relazione in Word.
- **Leggere**: PDF, Word, Excel, CSV e scansioni, citando la pagina.
- **Email e calendario**: legge Gmail e Google Calendar, prepara le bozze e le invia solo dopo il tuo sì.
- **Ricordare**: conserva i fatti utili su di te. Li puoi vedere, correggere e cancellare.
- **Comandare il PC**: programmi, siti, finestre, file, volume, giochi di Steam ed Epic, compiti in più passi.
- **Controllare il PC**: prestazioni, temperature, antivirus, aggiornamenti, pulizia.
- **Intrattenere**: musica dai tuoi file, YouTube, TikTok.
- **Telegram**: un bot privato per usarlo fuori casa.

## Come è fatto

```
 Tablet e telefono ──┐                       ┌── PC fisso: piccolo programma «Jarvis PC»
 (browser)           │   Tailscale (HTTPS)   │   si collega lui al server, nessuna porta aperta
                     ▼                       ▼
        Server Windows: app.py = cervello, voce, memoria, documenti, pagine
```

Il **server** è il computer che resta acceso, anche un vecchio portatile. Il **PC fisso** è facoltativo. Se hai un solo computer, può fare tutto lui.

## Cosa serve

| | |
|---|---|
| Server | Windows 10 o 11, 8 GB di RAM, internet. Non serve una scheda video |
| Spazio | Circa 2 GB: al primo avvio si scaricano voce e modelli |
| Dispositivi | Un browser aggiornato, per esempio Chrome o Edge |
| Account gratuiti | Almeno uno tra Groq, Gemini e Cloudflare. [Tailscale](https://tailscale.com) per usarlo da altri dispositivi |
| PC fisso, facoltativo | Windows 10 o 11. Per il modello locale è consigliata una scheda video con almeno 6 GB di memoria |

## Installazione sul server

1. **Scarica il progetto**: su questa pagina premi **Code → Download ZIP** ed estrailo in una cartella semplice, per esempio `C:\Jarvis`.
2. **Installa uv**, che si occupa di Python e delle librerie. Apri PowerShell e incolla:

   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

3. **Avvia**: doppio clic su **`Avvia Jarvis.bat`**. Se Windows mostra un avviso perché il file viene da internet, scegli **Ulteriori informazioni → Esegui comunque**.
4. **Aspetta il primo avvio**. Jarvis crea `config.txt` e scarica librerie, voce e volto 3D. Servono alcuni minuti. Lascia aperta la finestra nera: chiudendola spegni Jarvis.
5. Apri <http://127.0.0.1:5000> nel browser.

Funzionano già ora, timer, calcoli e agenda. Per le conversazioni serve una chiave: vedi sotto.

**Farlo partire con Windows**: premi `Win + R`, scrivi `shell:startup` e metti in quella cartella un collegamento ad `Avvia Jarvis.bat`.

## Chiavi gratuite per l'intelligenza artificiale

Ne basta una. **Groq** è la più utile, perché trascrive anche la voce.

| Servizio | Dove si crea | A cosa serve |
|---|---|---|
| Groq | <https://console.groq.com/keys> | Conversazione e trascrizione della voce |
| Gemini | <https://aistudio.google.com/apikey> | Conversazione e foto |
| Cloudflare | [Guida di Cloudflare](https://developers.cloudflare.com/workers-ai/get-started/rest-api/) | Conversazione. Servono ID account e token |
| Tavily, facoltativo | <https://app.tavily.com> | Ricerche web più precise |

1. Fai doppio clic su **`Password API.bat`** e scegli una password di almeno 12 caratteri. Mentre scrivi i caratteri non si vedono.
2. In Jarvis apri **Aspetto → Gestione API**, oppure <http://127.0.0.1:5000/cervello>, ed entra con quella password.
3. Scegli il servizio, incolla la chiave, premi **Salva** e poi **Verifica connessione**.

Le chiavi vengono protette con DPAPI, il sistema di Windows, e valgono solo per il tuo account su quel computer. Usa account gratuiti con la fatturazione disattivata, così non puoi avere addebiti.

Poi apri `config.txt` con il Blocco note, scrivi il tuo nome dopo `NOME_UTENTE=` e la tua città dopo `CITTA=`, salva e riavvia Jarvis.

## Usarlo da telefono e tablet

Serve Tailscale, una rete privata gratuita tra i tuoi dispositivi. Dà anche l'indirizzo HTTPS, senza il quale il browser del telefono non concede il microfono.

**Sul server**

1. Installa [Tailscale](https://tailscale.com/download) ed entra con il tuo account.
2. Apri il Prompt dei comandi e scrivi:

   ```
   tailscale serve --bg http://127.0.0.1:5000
   ```

   La prima volta può mostrare un link per attivare HTTPS: aprilo e conferma. ([Documentazione](https://tailscale.com/docs/features/tailscale-serve))
3. Copia l'indirizzo che compare. Somiglia a `https://nome-server.xxxx.ts.net`.

**Sul telefono o tablet**

1. Installa Tailscale ed entra con **lo stesso account**.
2. Apri quell'indirizzo nel browser.
3. Compare **Abbina questo dispositivo**. Scrivi il codice di 6 cifre, che leggi nella finestra nera sul server o in <http://127.0.0.1:5000/dispositivi>.
4. Consenti il microfono.
5. Dal menu del browser scegli **Aggiungi a schermata Home** per aprirlo come un'app.

L'abbinamento si fa una volta sola. Se perdi un dispositivo, toglilo da **Aspetto → Dispositivi abbinati**. Dettagli in [GUIDA-ACCESSO.md](GUIDA-ACCESSO.md).

> Non aprire porte sul router e non usare Tailscale Funnel: Jarvis va tenuto fuori da internet.

## Collegare il PC fisso

1. Sul PC installa Tailscale con lo stesso account.
2. Apri `https://nome-server.xxxx.ts.net/pc` e abbina il PC con il codice.
3. Premi **scarica Jarvis PC**, estrai il file e apri **`Installa Jarvis PC.bat`**.
4. Usa l'icona **Jarvis** sul desktop. Il programma parte con Windows e si aggiorna da solo quando aggiorni il server.

Il pacchetto scaricato contiene la chiave del tuo PC: non condividerlo.

**Modello sul PC (facoltativo).** Con una buona scheda video apri la scheda **SCHERMO** e premi **INSTALLA IL MODELLO**. Serve per far guardare lo schermo a Jarvis, per i compiti in più passi e per la modalità Locale.

| Modello | Da scaricare | Per chi |
|---|---|---|
| Qwen3.5 9B | circa 7 GB | scheda video con almeno 10 GB di memoria |
| Qwen3.5 4B | circa 4 GB | scheda video da 6 a 10 GB |
| Qwen3.5 2B | circa 3 GB | PC senza scheda video adatta |

**Temperatura del processore (facoltativo).** Windows non la dà ai programmi. In **PRESTAZIONI → Sensori e sistema** premi **ATTIVA IL SENSORE**: Jarvis installa LibreHardwareMonitor e il driver PawnIO. Non farlo se giochi con FACEIT, che blocca quel driver.

Tutto il resto è in [GUIDA-PC.md](GUIDA-PC.md).

## Funzioni facoltative

| Funzione | Come si attiva | Guida |
|---|---|---|
| «Hey Jarvis» su tablet e telefono | **Voce e ascolto → Ascolto**. Per farti riconoscere meglio premi **ALLENA LA MIA VOCE** | [Voce](GUIDA-VOCE.md) |
| «Hey Jarvis» sul PC | «attiva Hey Jarvis sul PC», oppure in Aspetto | [PC](GUIDA-PC.md) |
| Notifiche sul telefono | `GOTIFY=si` in config.txt e app Gotify | [Notifiche](docs/NOTIFICHE.md) |
| Google Calendar | Pagina `/briefing`: incolla l'indirizzo segreto in formato iCal | Istruzioni nella pagina |
| Gmail | <http://127.0.0.1:5000/briefing>, dal server. Serve un ID client OAuth gratuito di tipo «App desktop» | Istruzioni nella pagina |
| Bot Telegram | Pagina `/routine`: crea un bot con [BotFather](https://t.me/BotFather) e incolla il token | [Routine](GUIDA-ROUTINE.md) |
| Routine automatiche | Pagina `/routine`: scegli ora, giorni e contenuti | [Routine](GUIDA-ROUTINE.md) |
| Modalità Locale sul server | Installa Ollama e scarica un modello, poi premi **Locale** accanto alla chat | [Locale](docs/LOCALE.md) |
| Documenti | Metti i file nella cartella `documenti`, oppure **Memoria → Aggiungi file** | |
| Musica | Metti i file nella cartella `musica`, oppure indica altre cartelle in `MUSICA_CARTELLE` | [Media](GUIDA-MEDIA.md) |
| Competenze | **Aspetto → Competenze**: istruzioni su un argomento, che puoi modificare o aggiungere | [Competenze](GUIDA-SKILL-E-RICERCHE.md) |
| Memoria 3D e personalità | **Memoria → Mappa 3D e personalità** | [Memoria](GUIDA-MEMORIA.md) |
| Volto 3D | **Aspetto**: qualità, stile e colori | [Avatar](GUIDA-AVATAR.md) |

## Come si usa: frasi di esempio

Puoi scrivere o parlare. Sul PC **Ctrl + Spazio** attiva il microfono, **Esc** interrompe la risposta.

| Per | Di' |
|---|---|
| Iniziare la giornata | «buongiorno» |
| Timer | «timer pasta di 10 minuti», «quanto manca?», «aggiungi 2 minuti», «annulla tutti i timer» |
| Agenda | «ricordami domani alle 9 di chiamare il dentista», «cosa ho da fare oggi?» |
| Cercare | «cerca le ultime notizie sull'esplorazione di Marte», «fai una ricerca approfondita sulle pompe di calore» |
| Documenti | «cosa dice il contratto sulla disdetta?» |
| Email | «leggimi le email», «scrivi a Mario che arrivo alle 10», poi «invia email» |
| Memoria | «ricordati che il lunedì vado in piscina» |
| Musica e video | «metti la playlist studio», «metti su YouTube…», «apri TikTok» |
| Programmi | «apri il Blocco note e scrivi: comprare il latte», «metti Chrome a sinistra e Word a destra» |
| File | «trova la foto della patente», «sposta l'ultima bolletta in Documenti» |
| Schermo | «guarda il monitor 2 e dimmi cosa dice l'errore» |
| Giochi | «che giochi ho», «avvia Portal 2», «apri Steam e scarica Hades» |
| Stato del PC | «come sta il PC?», «che temperatura ha?», «quanto spazio libero ho?» |
| Prima di giocare | «attiva la modalità gioco», poi «ho finito di giocare» |
| Fermarlo | «basta», «stop», «fermati» |

Per cancellare, installare, inviare o chiudere qualcosa Jarvis chiede sempre conferma: rispondi «sì» o «no». Password, codici e pagamenti li inserisci sempre tu.

## Configurazione

Le impostazioni stanno in `config.txt`, creato al primo avvio da [`config.esempio.txt`](config.esempio.txt), dove ogni voce è spiegata. Dopo una modifica salva e riavvia Jarvis.

| Voce | A cosa serve |
|---|---|
| `NOME_UTENTE`, `CITTA` | Come ti chiama Jarvis, città per meteo e notizie |
| `NOTIZIE_REGIONE`, `NOTIZIE_LOCALI`, `NOTIZIE_FONTI_LOCALI` | Regione, paesi vicini e giornali locali |
| `ORDINE_FORNITORI` | Quale servizio AI provare per primo |
| `MODELLO_LOCALE` | Modello Ollama sul server. `no` per non usarlo |
| `LOCALE_SUL_PC` | `si`: la modalità Locale usa il modello del PC fisso quando è acceso |
| `TRASCRIZIONE_LOCALE` | `sempre`: la tua voce non esce mai dal server. `riserva`: solo se Groq non risponde. `no`: mai in locale |
| `SCHERMO_ONLINE` | `no`: le immagini dello schermo restano sul PC |
| `VOCE`, `KOKORO_CARICAMENTO` | Voce delle risposte. `richiesta` libera la RAM quando la voce locale non serve |
| `RIASSUNTO_ONLINE` | `no`: impedisce di riassumere la conversazione con un servizio online |
| `GOTIFY`, `NTFY_TOPIC` | Notifiche sul telefono |
| `MUSICA_CARTELLE` | Altre cartelle con la tua musica |
| `ACCESSO` | `dispositivi`: ogni dispositivo si abbina con un codice (consigliato) |
| `PORTA` | Porta del server. Se la cambi, ripeti il comando di Tailscale con quella nuova |

Altri dettagli in [docs/CONFIGURAZIONE.md](docs/CONFIGURAZIONE.md).

## Privacy e sicurezza

**Resta sul tuo computer**: chiavi, conversazioni, ricordi, agenda, documenti, profilo della voce, accesso a Google. Sono in `config.txt`, `dati/` e `documenti/`, esclusi da Git con [`.gitignore`](.gitignore).

**Esce verso servizi esterni**

- Le domande per l'AI, con ultimi messaggi, ricordi pertinenti e risultati utili, vanno al servizio scelto.
- La frase che pronunci va a Groq per la trascrizione. L'ascolto di «Hey Jarvis» avviene sul tuo server.
- Il testo delle risposte va al servizio vocale di Microsoft Edge, se usi le voci online.
- Password, IBAN, carte e chiavi riconosciute vengono nascoste prima dell'invio. Il filtro riconosce le forme più comuni, non tutte.
- In modalità **Locale** la chat resta tra il tuo dispositivo, il server e il tuo PC.

**Regole**

- Non pubblicare mai `config.txt`, `dati/`, `documenti/`, `modelli/`, `gotify/` o il pacchetto di Jarvis PC.
- Se una chiave finisce online, revocala dal sito del servizio. Cancellare il file non basta: resta nella storia di Git.
- L'indirizzo iCal del calendario vale come una password.

Per segnalare un problema di sicurezza leggi [SECURITY.md](SECURITY.md).

## Aggiornare, salvare, ripristinare

**Copia di sicurezza**: chiudi Jarvis e copia tutta la cartella in un posto privato.

**Aggiornare**

1. Chiudi Jarvis e fai la copia di sicurezza.
2. Scarica la nuova versione ed estraila sopra la cartella, scegliendo **Sostituisci**. `config.txt`, `dati`, `documenti`, `modelli` e `musica` non sono nel pacchetto, quindi restano i tuoi.
3. Avvia Jarvis e ricarica le pagine con **Ctrl + F5**. Jarvis PC si aggiorna da solo in circa un minuto.

**Tornare indietro**: rimetti la copia di sicurezza. Se hai [Git](https://git-scm.com), puoi anche usare `Salva versione.bat`, `Storia versioni.bat` e `Torna a una versione.bat`, che non salvano chiavi e dati.

Per cambiare computer leggi [docs/INSTALLAZIONE.md](docs/INSTALLAZIONE.md). Le chiavi protette vanno reinserite.

## Se qualcosa non funziona

| Problema | Cosa fare |
|---|---|
| «Manca il programma uv» | Ripeti il passo 2 dell'installazione, poi chiudi e riapri la finestra |
| Jarvis non risponde alle domande | In `/cervello` controlla che almeno un servizio sia verde. Se è finita la quota, aggiungi un secondo servizio |
| Il telefono non si collega | Controlla che Tailscale sia acceso con lo stesso account. Poi scollegalo e ricollegalo |
| Un PC non si collega | Tasto destro sull'icona di Tailscale, **Disconnect**, poi **Connect**. Se non basta apri lì `Controlla collegamento.bat`, che dice dove si ferma |
| Si apre un'altra pagina | L'indirizzo di Jarvis è senza `:8443`, che è la porta delle notifiche |
| Il microfono non parte sul telefono | Usa l'indirizzo `https://`, non quello con i numeri, e consenti il microfono al sito |
| «Hey Jarvis» non si attiva | Guarda il motivo in **Voce e ascolto → Ascolto**, poi prova **ALLENA LA MIA VOCE** |
| Il volto 3D non compare | Al primo avvio serve internet. Riavvia Jarvis e ricarica con Ctrl + F5 |
| Pagina strana dopo un aggiornamento | Ricarica con Ctrl + F5 |
| Sei rimasto chiuso fuori | Sul server apri <http://127.0.0.1:5000/dispositivi> |
| «Il PC fisso non è collegato» | Apri Jarvis dall'icona sul desktop di quel PC |
| Altro | Leggi la finestra nera e `dati/errori.log`. Prima di mandarli a qualcuno togli i dati personali |

## Per chi sviluppa

```
app.py              avvio del server
jarvis/             moduli: ai, voice, memory, services, media, pc, tools, api, infrastructure
static/             pagine, stile, volto 3D
agente_pc/          programma per il PC fisso, solo libreria standard di Python
competenze/         istruzioni per argomento
tests/              test automatici
docs/               documentazione tecnica
```

- **Test**: `Esegui test.bat`, oppure `uv run --python 3.12 app.py --test`. Lavorano su una copia del progetto, senza toccare i tuoi dati o consumare quota. Un solo gruppo: `app.py --test timer`. Le prove delle pagine richiedono Playwright e Chrome.
- **Interfaccia**: `static/js/pc.js`, `static/js/jarvis.js` e i relativi CSS sono generati. Modifica le parti e poi esegui `uv run --python 3.12 componi_interfaccia.py`.
- **Librerie**: hanno versioni fisse in `app.py` e `app.py.lock`.

Da leggere: [indice delle guide](docs/index.md), [architettura](docs/ARCHITETTURA.md), [sviluppo](docs/SVILUPPO.md), [frontend](docs/FRONTEND.md), [novità](CHANGELOG.md).

## Limiti noti

- È pensato per Windows e per l'italiano.
- I servizi gratuiti hanno limiti giornalieri, che possono cambiare.
- Le voci online di Edge e alcune ricerche usano servizi non ufficiali: possono smettere di funzionare.
- Il download da Epic Games usa un comando che Epic non documenta, quindi può non partire.
- Un'AI può sbagliare: controlla le informazioni importanti.

## Crediti

- [ICT-FaceKit](https://github.com/ICT-VGL/ICT-FaceKit) (MIT): forma ed espressioni del volto, incluse nel progetto. Dettagli in [FONTI.txt](static/avatar/risorse/FONTI.txt).

Questi componenti si installano o si scaricano al primo avvio, ognuno con la sua licenza:

- [three.js](https://threejs.org) (MIT), con il modello *Infinite, 3D Head Scan* di Lee Perry-Smith (CC BY 3.0) e `facecap.glb` dagli esempi ufficiali.
- [openWakeWord](https://github.com/dscripka/openWakeWord) per «Hey Jarvis». I modelli pronti sono **CC BY-NC-SA 4.0: solo uso non commerciale**.
- [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) e [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) per la voce offline, [edge-tts](https://github.com/rany2/edge-tts) per quella online.
- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) per la trascrizione sul server, [Vosk](https://alphacephei.com/vosk/) per la conferma della parola di attivazione.
- [MediaPipe](https://github.com/google-ai-edge/mediapipe) per lo sguardo, [MiniLM](https://huggingface.co/Xenova/paraphrase-multilingual-MiniLM-L12-v2) per la ricerca nei ricordi.
- [Flask](https://flask.palletsprojects.com), [requests](https://requests.readthedocs.io), [DDGS](https://github.com/deedy5/ddgs), pypdf, pypdfium2, openpyxl, python-docx, SymPy, mutagen, NumPy, Pillow.
- Dati: [Open-Meteo](https://open-meteo.com), Google News, ANSA. Notifiche: [Gotify](https://gotify.net), [ntfy](https://ntfy.sh).

## Licenza

Il codice è distribuito con licenza [MIT](LICENSE). I componenti di terze parti mantengono le proprie licenze.
