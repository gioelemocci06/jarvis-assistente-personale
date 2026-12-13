J.A.R.V.I.S. — Just A Rather Very Intelligent System
A free, private, Italian-speaking personal assistant that lives on your own computer
🇬🇧 English · 🇮🇹 Italiano
![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Platform: Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6)
![Python 3.12](https://img.shields.io/badge/python-3.12-3776AB)
![Language: Italian](https://img.shields.io/badge/assistant%20language-Italian-009246)
![Cost: 0 €](https://img.shields.io/badge/cost-0%20%E2%82%AC-success)
J.A.R.V.I.S. is a voice assistant with a futuristic HUD interface and a talking 3D head. It runs on your own Windows
laptop, and you use it from a tablet, a phone or a desktop PC, at home or away. It talks with you, remembers what
matters, reads your email and your calendar, prepares your morning briefing, searches the web and checks its sources,
solves math step by step, answers questions about your documents, plays music and videos, sends notifications to your
phone, and can act as a full control center for your desktop PC: performance, temperatures, antivirus, updates,
cleanup.
It was built with three rules in mind:
It costs nothing. Only services with a real free plan are used. No subscriptions, no credit card, no mandatory
billing.
Your data stays with you. Keys, memories, conversations, documents and tokens are stored on your laptop and are
never uploaded anywhere by Jarvis.
It never pretends. If something is not available (a sensor, a permission, a service), Jarvis says so instead
of inventing an answer, and anything that sends, deletes or installs asks for your confirmation first.
> **Language note:** Jarvis listens, speaks and answers **in Italian**, and its interface is in Italian. The
> documentation is available in English and Italian. The example commands below are shown in Italian with an English
> translation.
> *Hobby project, independent and non-commercial: not affiliated with or endorsed by Marvel or Disney. The name is a
> tribute.*
![Tablet interface](docs/schermata-tablet.jpg)
![Desktop PC control center](docs/schermata-pc.jpg)
(Screenshots with sample data.)
---
Table of contents
Highlights
Feature tour
Conversation, voice and the 3D head
A brain that never gives up
Instant commands without AI
Memory
Agenda, timers, alarms and reminders
Morning briefing
Email (Gmail)
Up-to-date information with source checking
Math, step by step
Your documents
Music, YouTube and TikTok
Desktop PC: remote control
Desktop PC: control center
Notifications on your phone
One assistant, many screens
Things you can say
How it works
Getting started
Configuration
What it costs: the free services
Privacy and security
Version history and tests
Project structure
Known limitations
Contributing
Credits and third-party components
License
---
Highlights
🎙️ Hands-free: say "Hey Jarvis" and talk. Interrupt him at any time.
🧠 Four AI providers with automatic fallback (Groq, Gemini, Mistral, OpenRouter), plus an optional offline
model on your laptop with Ollama.
⚡ Instant answers without AI for time, timers, alarms, math, agenda, reminders and PC commands: no waiting,
no quota used.
🌅 Morning briefing: events, important email, weather and news in one sentence: "buongiorno".
✉️ Gmail: reads your mail aloud and writes email for you, but sends only after your «sì».
🔎 Web search that checks its sources: how many independent sources, whether they are official, how recent,
and whether they contradict each other.
📚 Talk to your documents: PDF, Word, Excel and CSV, scanned pages included, with page citations.
➗ Math tutor: equations, systems, derivatives, integrals, limits, finance, with every step and a final check.
🎵 Music, YouTube and TikTok with the official players, controlled by voice.
🖥️ Desktop PC control center: live CPU/GPU/RAM/disk/network, real temperatures, Microsoft Defender, Windows
Update, drivers, program updates, junk cleanup, processes, scheduled maintenance.
📱 Phone notifications for timers and reminders, even with the screen off.
🔒 Private by design: everything personal stays on your laptop; no open ports; Gmail cannot delete anything.
💶 0 € forever: only free plans, no credit card.
---
Feature tour
Conversation, voice and the 3D head
Wake word: "Hey Jarvis" is detected on the laptop with openWakeWord.
The continuous listening never leaves your computer. It can be turned off.
Speech recognition with Whisper on Groq (free plan): only the sentence you say after the wake word is sent.
Natural voice: the default is a natural online Microsoft Edge neural voice; if it is not reachable, Jarvis
switches by itself to Kokoro, a high-quality voice that runs offline on
the laptop, and finally to the device's own voice. It never stays silent.
Speaks like a person, not like a screen reader: before talking, the text is prepared for the ear. Times
("14:30" → "fourteen thirty"), dates, prices, percentages, units (km/h, °C), abbreviations and acronyms are read
correctly; links, code and emoji are skipped.
Tone that follows the content: calmer for explanations, professional for news, firmer for warnings, friendlier
for greetings. Voice, speed, pitch, volume and warmth can be adjusted from the side drawer, with a preview button and
a "restore recommended" button.
Starts talking immediately: the answer is streamed and spoken sentence by sentence while it is still being
written, with no gaps between sentences.
Interrupt at any time: the INTERROMPI button, the Esc key, saying "Hey Jarvis" again, or saying "basta",
"stop", "zitto". If you were talking by voice, Jarvis goes straight back to listening.
A 3D head that talks: a realistic head rendered with three.js, with lip movement in sync
with the voice, blinking and eye movement, inside a dark, minimal HUD.
Cards instead of walls of text: timers, agenda items, weather, news, email drafts, music and documents appear as
tidy cards next to the conversation.
A brain that never gives up
Multi-provider fallback: Groq, Google Gemini, Mistral and OpenRouter, in the order you choose. When one service
reaches its daily free limit, is slow or does not respond, Jarvis moves to the next one automatically. You only need
one key to start.
The right effort for each question: every question is classified as quick, normal or deep. Small talk gets
a fast, cheap model; research, documents and math get a larger model, more context and more tool calls.
Only the tools that are needed: tool descriptions and instructions are sent to the AI only when the question
needs them (for example the email tool only when you talk about email). This saves tokens, which keeps the free
plans going for longer and makes answers faster.
Optional offline model: with Ollama, a small Qwen model on the laptop answers when the
free quotas run out or the internet is down, and can still use timers, agenda, calculator, memories, weather and
email drafts.
Background work while idle: when Jarvis has been quiet for a while, the local model summarizes older parts of the
conversation and saves useful facts you mentioned. It stops immediately when you speak, so it never slows you down.
Instant commands without AI
Many everyday requests are understood directly by Jarvis, without calling any AI service: the current time and date,
creating and cancelling timers, alarms at a given time, quick calculations and percentages, reading and adding agenda
items, reminders, reading your important email, the morning briefing, confirming or cancelling an email, video and
TikTok controls, and many desktop PC commands. These answers are instant and use no quota.
Memory
Long-term memory: Jarvis remembers important facts about you (where you live, your preferences, people you
mention) and uses the relevant ones when they help.
No duplicates, no stale facts: if you say something new about the same topic (for example you moved to another
city), the old fact is replaced, not kept alongside.
You are in control: in the RICORDI drawer (and on the PC page) you can see, add, edit and delete every memory.
You can also say "dimentica che…" ("forget that…").
Conversation memory: the AI receives the last 10 messages, and the previous answer almost in full, so follow-ups
like "tell me more about the third point" work. Older messages are condensed into a running summary, written by the
local model if available, otherwise by a fast online model only every few messages.
Agenda, timers, alarms and reminders
Timers and alarms by voice or text, with names ("timer pasta 10 minuti"), listing and cancelling. They ring
wherever Jarvis is open and can also reach your phone.
Agenda: add, list, modify and delete appointments in natural language. Jarvis warns you in advance, aloud.
Reminders: "ricordami di chiamare Marco alle 18".
Google Calendar (read-only, through your private iCal address) is merged with Jarvis' own agenda when you ask
what's on.
Morning briefing
Say "buongiorno", "fammi il briefing" or "com'è la mia giornata" and Jarvis tells you, in one go:
today's events from Google Calendar and from his own agenda (recurring events, exceptions and time zones are
handled correctly);
your important unread email (sender and subject);
the weather for your city;
the top news.
The briefing is composed directly on the laptop: it is instant and uses no AI quota. Calendar and Gmail are connected
from a dedicated page, `/briefing`.
Email (Gmail)
Read: "leggimi le email", "ci sono mail di Mario?", "email di oggi". Important unread messages are read in a
natural sentence (sender and subject).
Write: "scrivi a Mario che domani arrivo alle 10". Jarvis writes a proper email on your behalf (greeting,
body, signature), finds the recipient's address, and shows you a draft card with INVIA / ANNULLA buttons
while reading the draft aloud.
Sent only after your «sì»: the AI can only prepare a draft. The actual sending is triggered exclusively by you,
saying or typing "sì" or pressing INVIA. The AI has no way to send on its own. Each draft is valid once and
expires after 10 minutes.
Smart recipient lookup: Jarvis first looks at people you have written to (the most reliable addresses), then
at senders of mail you received, and ignores automatic senders such as social network notifications, no-reply
addresses and newsletters. If several people match, it asks which one you mean. If nobody matches, it asks you for
the address, which you can dictate ("marina punto rossi chiocciola gmail punto com"), and remembers it after the
email is sent. Results are cached so the next email to the same person is instant.
Minimal permissions: only `gmail.readonly` and `gmail.send`. Jarvis cannot delete, archive or modify any
email. Your Google tokens stay on the laptop.
Up-to-date information with source checking
Web search with verification: every web answer states how many independent sources confirm it, whether any
of them is official, how recent they are, whether there are contradictions, and whether the information
is confirmed, likely or unverified. Jarvis can open and read full pages when a snippet is not enough. Optional
Tavily support for more precise results.
News: Google News and ANSA feeds merged, without duplicates, grouped by category: local (your town and
the towns you list), region, Italy, world, technology & AI, sport. For each story you get date, outlet,
link and how many outlets are reporting it. Your favourite local newspapers can be prioritized.
Weather from Open-Meteo (free, no key): current conditions and forecast for your city
or any place you name.
Football: results and upcoming matches of a team.
Cinema: what's coming out at the cinema on a given day.
Math, step by step
A dedicated math engine based on SymPy solves equations, systems, percentages,
proportions, trigonometry, logarithms, derivatives, integrals, limits, unit conversions, loans and interest.
It shows every step and a final check of the result, like a good tutor, instead of a bare number.
A precise calculator handles sums, averages and percentages without the rounding mistakes language models make.
Your documents
Drop PDF, Word, Excel and CSV files into the `documenti` folder. Jarvis indexes them on the laptop and answers
questions about their content, citing the pages.
Scanned documents are read with the OCR built into Windows (free, offline).
It can look at a page: charts, diagrams, tables, formulas and scanned pages can be analyzed visually ("explain
chart 3.2 on page 14"), and the page is shown to you at the same time.
List, search and read documents by voice.
Music, YouTube and TikTok
Your music: MP3, M4A, FLAC, OGG and WAV files from the `musica` folder and Windows' Music folder, played on the
tablet with cover art, title and artist. "metti Nuvole Bianche", "metti un po' di musica", shuffle,
next/previous, volume, "cosa sta suonando?".
Playlists by voice: create, add the current song, play, list, remove, delete.
YouTube: search and play with the official player; pause, resume, skip, volume, full screen, all by voice.
Spotify (Free accounts): Jarvis opens searches and tracks in Spotify. Spotify's API does not allow free accounts
to be controlled remotely, so Jarvis says so honestly; on the desktop PC, play/pause/next work with the media keys.
TikTok with the official embed player and real public videos: search, next/previous, pause, mute, save
favourites, open the original. An autopilot scrolls for you, with a smart mode that learns what you like from
what you watch to the end and what you skip, and configurable timing (let it finish, skip after N seconds, maximum
watch time).
Desktop PC: remote control
Install a tiny agent on a second Windows PC (about 15 MB of RAM, idle when not working; Python standard library only)
and Jarvis can, from any of your screens:
open and close programs and websites;
change the volume, control music, manage windows;
lock the PC;
look at the screen and tell you what's on it ("cosa c'è sul mio schermo?").
The agent connects out to the laptop over Tailscale with a secret key: no port is opened on the PC. It updates
itself whenever you update Jarvis on the laptop. All the heavy work (AI, voice, vision) stays on the laptop.
Desktop PC: control center
The `/pc` page turns the desktop PC into a blue, HUD-style control center, with the same 3D head and voice:
Tab	What you get
Overview	Health of the PC at a glance, active warnings, quick actions
Performance	CPU, GPU, RAM, disks, network, sensors; charts over 1/5/15/60 minutes; warning thresholds
Security	Microsoft Defender status, protection, definitions, scans (quick/full), threat history
Updates	Windows Update, drivers (from Windows Update, verified by Microsoft), program updates with `winget`, with the official app of your graphics card maker suggested for GPU drivers
Cleanup	Analysis of junk files (temporary files, caches, Recycle Bin) and how much space you can free
Processes	What is using resources, startup programs and services
Maintenance	Scheduled automatic checks and a self-test that shows exactly what works on your PC
Controls	Quick commands, windows, agenda and memories
Log	Every operation performed, with time, origin and result
Everything is also available by voice: "mostrami le temperature", "quanta RAM è occupata?", "controlla la
sicurezza del PC", "esegui una scansione antivirus", "cerca aggiornamenti dei driver", "aggiorna Chrome",
"quanto spazio posso liberare?", "svuota il cestino".
Safety rules, enforced in code:
Nothing is deleted, installed, updated or closed without your explicit confirmation (button or a spoken "sì").
Downloads, documents, photos, game saves and personal files are never touched by cleanup.
Microsoft Defender and other protections are never turned off.
Administrator rights are requested through the normal Windows UAC prompt only for the single operation that needs
them; the agent never stays elevated.
Temperatures and sensors come only from real sources (Windows, `nvidia-smi`, optionally
LibreHardwareMonitor). If a sensor is missing, the page
says "non disponibile" instead of showing a made-up value.
Notifications on your phone
Timers, alarms and reminders can reach your phone with sound and vibration, even with the screen off:
Gotify: a small notification server that Jarvis downloads, starts and stops by itself on
your laptop. No account, no external service; reached through Tailscale.
ntfy as a simple alternative.
One assistant, many screens
Tablet / phone: the main HUD interface, installable on the home screen like an app (PWA).
Desktop PC: its own workstation-style page and control center.
Laptop: the brain, also usable directly in the browser.
Everything is reachable from anywhere through Tailscale (free private network, HTTPS),
while the server itself only listens on `127.0.0.1` and is never exposed to the internet.
---
Things you can say
Italian (what you say)	English (what it means)
Hey Jarvis, che ore sono?	What time is it?
Timer pasta 10 minuti	Set a 10-minute timer called "pasta"
Svegliami alle 7:30	Wake me up at 7:30
Ricordami di chiamare Marco alle 18	Remind me to call Marco at 6 pm
Cosa ho in agenda domani?	What's on my agenda tomorrow?
Buongiorno	Give me my morning briefing
Leggimi le email	Read me my email
Scrivi a Mario che domani arrivo alle 10	Write to Mario that I'll arrive at 10 tomorrow
Sì / No	Send / cancel the email draft (or confirm/cancel a PC operation)
Che tempo fa domani a Roma?	What's the weather in Rome tomorrow?
Ultime notizie di tecnologia	Latest technology news
Risolvi 2x² − 5x + 3 = 0	Solve this equation (with steps)
Cosa dice il contratto sulla disdetta?	What does the contract say about cancellation?
Spiegami il grafico a pagina 14	Explain the chart on page 14
Metti un po' di musica rilassante	Play some relaxing music
Aggiungi questa alla playlist studio	Add this song to the "studio" playlist
Apri TikTok e attiva l'autopilota	Open TikTok and start the autopilot
Apri Spotify sul PC	Open Spotify on the desktop PC
Cosa c'è sul mio schermo?	What's on my screen?
Mostrami le temperature	Show me the temperatures
Esegui una scansione antivirus	Run an antivirus scan
Quanto spazio posso liberare?	How much space can I free up?
Ricorda che sono allergico alle noci	Remember that I'm allergic to nuts
Basta	Stop talking
---
How it works
```
 Tablet / phone ─────┐                      ┌── Desktop PC: small agent (jarvis_pc.pyw)
 (browser, PWA)      │  Tailscale (HTTPS)   │   connects out to the laptop, no open ports
                     ▼                      ▼
        Windows laptop: app.py (Flask) = brain, voice, memory, documents, web pages
                     │
                     ├── AI providers (free plans): Groq · Gemini · Mistral · OpenRouter
                     ├── Optional offline model: Ollama (Qwen)
                     ├── Data: Open-Meteo, Google News/ANSA RSS, web search, Gmail, Google Calendar (iCal)
                     └── Local: OCR (Windows), Kokoro voice, openWakeWord, SymPy, document index
```
What happens when you ask something:
Your voice is transcribed (or you type).
Local commands are tried first: if the request is a timer, the time, a calculation, an agenda item, an email
confirmation and so on, Jarvis answers instantly without AI.
Otherwise the question is classified (quick / normal / deep), and only the relevant instructions, memories and
tools are attached.
The AI answers or calls tools (web search, documents, weather, email draft, PC…). Tool results go back to the AI
until the answer is ready. If a provider fails, the next one takes over.
The answer is streamed to the screen, prepared for speech and spoken sentence by sentence, with cards for timers,
events, drafts and media.
The project is plain Python + Flask on the server and plain HTML/CSS/JavaScript in the browser (no build step).
Dependencies are declared inline in `app.py` (PEP 723) and installed automatically by
uv.
---
Getting started
Requirements: a Windows 10/11 laptop (8 GB RAM is enough) and an internet connection. Optional: a tablet or phone,
a second Windows PC.
Download the project (Code → Download ZIP) and extract it to `C:\Jarvis`.
Install uv (it installs Python and the libraries by itself). Open PowerShell and run:
```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```
Double-click `Avvia Jarvis.bat`. The first time it creates `config.txt` from `config.esempio.txt` and downloads
the libraries (a few minutes).
Open `config.txt`, paste a free Groq key (https://console.groq.com/keys) after `GROQ_API_KEY=`, write your
name in `NOME_UTENTE=` and your city in `CITTA=`. Save and start Jarvis again.
Open http://127.0.0.1:5000 in the browser and say hello (in Italian 🙂).
📖 Full step-by-step guide, written for non-programmers: tablet and Tailscale, voice, documents, Ollama, Google
Calendar, Gmail (Google Cloud setup without a credit card), phone notifications, desktop PC, troubleshooting:
docs/GUIDE.md · in Italian: docs/GUIDA.md
---
Configuration
All settings live in `config.txt` (created from `config.esempio.txt`, which is commented in English and Italian).
Setting	Purpose
`GROQ_API_KEY`, `GEMINI_API_KEY`, `MISTRAL_API_KEY`, `OPENROUTER_API_KEY`	Free AI keys: one is enough, more give more fallback
`ORDINE_FORNITORI`	Order in which providers are tried
`NOME_UTENTE`, `CITTA`	How Jarvis addresses you; your city for weather and local news
`NOTIZIE_REGIONE`, `NOTIZIE_LOCALI`, `NOTIZIE_FONTI_LOCALI`	Your region, nearby towns and favourite local newspapers
`MODELLO`, `MODELLI_RISERVA`	Main and backup models (defaults are fine)
`MODELLO_LOCALE`, `OLLAMA_INDIRIZZO`	Offline model with Ollama (`no` to disable)
`TAVILY_API_KEY`	Optional: more precise web search (free plan)
`VOCE`, `VOCE_TONO`, `VOCE_VELOCITA`, `KOKORO_QUALITA`, `PAROLA_ATTIVAZIONE`	Voice and wake word
`GOTIFY`, `GOTIFY_PORTA`, `NTFY_TOPIC`, `NTFY_SERVER`	Phone notifications
`OCR`, `OCR_FIGURE`, `MUSICA_CARTELLE`	Documents and music
`CALENDARIO_ICAL`, `GMAIL_CLIENT_ID`, `GMAIL_CLIENT_SECRET`	Briefing (easier from the `/briefing` page)
`PORTA`, `APRI_BROWSER`	Technical options
---
What it costs: the free services
Service	Used for	Cost
Groq	Main AI, speech recognition (Whisper), image understanding	Free plan
Google Gemini	Backup AI, image understanding	Free plan
Mistral	Backup AI	Free plan
OpenRouter	Backup AI (`:free` models)	Free models
Tavily	Optional web search	1,000 free searches/month
Open-Meteo	Weather	Free, no key
Google News, ANSA	News (public RSS feeds)	Free
Gmail API, Google Calendar iCal	Email and calendar	Free, no billing needed
Tailscale	Private network between your devices	Free personal plan
Ollama, Kokoro, openWakeWord, Windows OCR	Offline AI, voice, wake word, OCR	Free, local
Gotify / ntfy	Phone notifications	Free (self-hosted / free service)
No paid plan, no credit card and no billing activation are ever required. Free plans have daily limits; Jarvis
spreads the work across providers and switches automatically when one runs out.
---
Privacy and security
What stays on your laptop: keys (`config.txt`), conversations, memories, agenda, documents and their indexes,
voice models, Google tokens and contacts (`dati/`). All of them are excluded from Git by `.gitignore`:
never upload them to GitHub.
What leaves your laptop: questions that need the AI go to the chosen provider with the useful context (recent
messages, relevant memories, tool results). When you speak, the audio of that sentence goes to Groq for transcription
(the continuous wake-word listening stays local). With the Edge voices, the text of the answers goes to Microsoft's
speech service. Local commands and the briefing are composed on the laptop.
Network: the server listens only on `127.0.0.1`. Other devices reach it through Tailscale (HTTPS, private to your
account). The desktop PC agent connects out to the laptop with a secret key and opens no ports.
Gmail: only `gmail.readonly` and `gmail.send`; no delete, archive or modify. Sending requires your explicit
confirmation, and the AI's tool list does not contain any way to send.
Desktop PC: confirmations for every destructive or important operation, UAC only when needed, an audit log of
everything, Defender never disabled, personal files never cleaned.
Secrets are never shown back in the web pages once saved.
Found a security problem? Please read `SECURITY.md` and report it privately.
---
Version history and tests
Local version history with Git: `Salva versione.bat` saves the current state, `Storia versioni.bat` lists the
saved versions and what changed, `Torna a una versione.bat` goes back to a saved version (the current one is saved
first, so you can always go forward again). Keys and personal data are never included.
Automatic tests: `Esegui test.bat` (or `uv run --python 3.12 app.py --test`) runs the test suite on a copy of
the project, without touching your data and without using any AI quota. It covers local commands, timers and math,
memory, versioning, calendar parsing (recurring events, exceptions, time zones), Gmail (permissions, PKCE login,
reading, sending, recipient lookup), the email confirmation flow, the briefing, PC updates and news.
---
Project structure
```
app.py                 startup, main routes, answer loop, tools
cervello.py            AI providers, models and automatic fallback
comandi_locali.py      instant commands without AI
modello_locale.py      optional offline model (Ollama)
rotte/                 pages and APIs by topic (pc.py, briefing.py)
strumenti/             calendar (iCal), mail (Gmail), briefing
agenda.py              agenda, timers, alarms, reminders
documenti.py, ocr.py   document index, search, OCR
notizie.py, ricerca.py, dati_live.py   news, web search with verification, weather/football/cinema
matematica.py          step-by-step math engine (SymPy)
musica.py, media.py, tiktok.py         music, YouTube, TikTok
voce.py, voce_testo.py, ascolto.py     text-to-speech, speech preparation, wake word
gotify.py              phone notifications
pc_remoto.py, sistema_remoto.py        desktop PC connection and control center (laptop side)
agente_pc/             the agent to install on the desktop PC
static/                web pages (index.html = tablet, pc.html, briefing.html) with css/ and js/
tests/                 automatic tests
docs/                  guides (GUIDE.md, GUIDA.md) and screenshots
```
File, function and variable names, as well as code comments, are in Italian, like the assistant.
---
Known limitations
Designed for Windows and for the Italian language. Some features (OCR, desktop PC control) use Windows APIs.
Free services have daily limits; with heavy use Jarvis may switch to smaller or slower models.
Some parts rely on unofficial services (Edge online voices, DDGS search): they may stop working if those services
change. Jarvis falls back to alternatives where possible.
Gmail in Google's "Testing" mode must be reconnected every 7 days (one minute, from the `/briefing` page).
Spotify cannot be controlled remotely with a free account (Spotify API limitation).
CPU and motherboard temperatures require LibreHardwareMonitor; without it, only the sensors Windows exposes are shown.
Some antivirus programs may block the desktop PC agent; an exception for its folder may be needed.
---
Contributing
Issues and suggestions are welcome. If you report a problem, include the error shown in the black console window, but
never paste your keys or personal data. Pull requests should keep the project's principles: free services only,
no fake features, confirmation before any destructive action, and compatibility with Android tablets. Please run
`Esegui test.bat` before submitting.
---
Credits and third-party components
These components are not included in the repository: they are installed or downloaded on first start, each with
its own license.
three.js (MIT) for the 3D head; "Infinite, 3D Head Scan" model by Lee Perry-Smith
(Creative Commons Attribution 3.0) and `facecap.glb`, both from the official three.js examples.
openWakeWord for "Hey Jarvis": the pre-trained models are licensed
CC BY-NC-SA 4.0 (non-commercial use only).
Kokoro / kokoro-onnx for
the offline voice, edge-tts for the online voices.
Flask, requests,
DDGS, pypdf, pypdfium2, openpyxl, python-docx, SymPy,
mutagen, numpy, Pillow (see the header of `app.py`).
Gmail API and Google Calendar (Google), Ollama, Tailscale,
Gotify, ntfy.
Data: Open-Meteo, Google News and ANSA (public RSS feeds), Microsoft Defender, Windows
Update and `winget`.
---
License
The code of this project is released under the MIT license. The third-party components listed above keep
their own licenses.
Made with patience, curiosity and a lot of "Hey Jarvis". 🤖
