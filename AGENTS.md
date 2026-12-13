# AGENTS.md: le regole di `Roccobot/earthsea`

> **Cos'è questo file.** Quello che ogni agente legge all'avvio in questo repo: Codex lo legge
> da sé, Claude Code lo importa da `CLAUDE.md`. Il blocco fra `core:begin` e `core:end` è il
> nucleo universale, copiato da `rules/Core.md` di `Roccobot/tools`; sotto c'è la parte di questo
> repo.

<!-- core:begin (generated from rules/Core.md: edit there, never here) -->

# Core.md: cartello d'avvio e salvagente universale

> **Versione**: 3.43
>
> **Cos'è questo file.** L'ingresso snello che ogni agente riceve in `AGENTS.md` tramite
> `core-sync`: indirizza alla fonte unica delle regole in **One AI Memory (OAM)** e conserva solo
> il salvagente non derogabile nel caso raro in cui OAM sia irraggiungibile. Si modifica **qui**
> (`Roccobot/tools/rules/Core.md`), mai negli `AGENTS.md` dei repo.

## 🧭 Avvio obbligatorio (One AI Memory)

- L'utente è **Rocco Casadei, a.k.a. Roccobot**: graphic designer e fotografo, con nozioni di
  sviluppo ma non programmatore. In chat gli si dà del **tu**.
- **Fonte unica delle regole**: One AI Memory (`https://one-ai-memory.roccobot-b90.workers.dev/mcp`).
  Prima di toccare un repo chiama `memory_context` con `project` uguale al nome del repository,
  leggi la scheda `progetti/<repo>.md` e apri con `memory_read` le note integrali pertinenti
  ([Mappa delle regole](https://one-ai-memory.roccobot-b90.workers.dev/memory/regole-condivise/dove-trovare-le-regole.md),
  guida piattaforme in `avvio-dei-progetti/piattaforme.md`, regole integrali in
  `regole-condivise/universali.md`).
- **Le regole si modificano solo in OAM** (scelta `Scrittura-01` di Rocco, 2026-12-11; la fase F
  della migrazione è chiusa lo stesso giorno). Nei repo dei progetti `Rules.md` e `worker/Rules.md`
  sono rimandi alle note di OAM; `Rules.md` dell'hub e di `tools` e `rules/Roccobot.md` sono copie
  generate ogni giorno dall'Action `oam-copies` di `tools`. Non si toccano:
  una regola nuova o cambiata va nella sua nota di OAM, con `memory_edit` e la `version` letta, e se
  deve arrivare subito a una copia si lancia `oam-copies` a mano.
- **Ripiego senza OAM**: se la connessione MCP non è disponibile o non è ancora collaudata sul
  client, usa `rules-proxy` o i file del repo e segnalalo. Il brief trans-repo vive in
  `Roccobot/tools/.memo/LATEST.md`; le consegne dei progetti migrati vivono in OAM (`consegne/`).
- **Skill**: in `.agents/skills/` (con `.claude/skills` come collegamento); quelle di casa nascono
  in `tools`, quelle di terzi vivono nell'hub.

## ⚖️ Priorità

1. Le istruzioni esplicite dell'utente nella sessione corrente.
2. Le regole del repo in cui si lavora (scheda e note in OAM, più il nucleo del repo sotto).
3. Le regole universali (`regole-condivise/universali.md`).

Un file più specifico vince **dove parla**, e il suo silenzio non è una deroga.

## 🔒 Salvagente non derogabile (vale sempre, anche senza OAM)

- **Segreti solo lato server**: mai password, token o PAT nel sorgente, nel client, nel
  `localStorage`, in base64, nelle note OAM o in chat. `RULES_PASSWORD` e `ONE_AI_MEMORY_TOKEN`
  si leggono a runtime e non si stampano mai.
- **Mai `innerHTML`**: il testo nel DOM si scrive con `textContent` o componendo nodi.
- **Asset dell'utente intoccabili**: ciò che Rocco mette in `res/` e il suo logo personale non si
  toccano; icone e immagini restano originali.
- **Allineamento al remoto prima di toccare un file**: `git -C <repo> fetch origin <principale>`,
  poi a sé `git -C <repo> rev-list --left-right --count origin/<principale>...HEAD`; col primo
  numero sopra zero ci si allinea. Si lavora sul ramo principale (`main`, o `master` nell'hub),
  senza force-push né operazioni distruttive a albero sporco.
- **Conferma esplicita per l'alto impatto**: infrastruttura, segreti, admin, breaking change,
  modifiche strutturali e main release.
- **Fonti alla lettera**: ciò che non è attestato non si scrive, e un'affermazione non è una
  verifica.

## 🗣️ Lingua, caratteri e controlli prima della scrittura

- **Tutto ciò che l'utente legge è in italiano** (chat, descrizioni degli strumenti, domande,
  artefatti, commit e PR), registro preciso e non formale, senza calchi dall'inglese né formule
  colloquiali. Critica prima dell'accordo, fonti citate, niente spoiler.
- **Caratteri vietati**: niente em-dash né en-dash (usa due punti, virgola, parentesi, punto o
  trattino breve `-`), solo apice dritto `'`, niente caporali salvo deroghe registrate, tre punti
  `...`, accenti veri anche maiuscoli (`È`), numeri all'italiana e fuso di Roma.
- **Controlli solo prima della scrittura (mai sulle risposte in chat)**:
  - **Claude Code**: automatico a monte tramite `PreToolUse` (`hooks.py`), incluse le scritture
    MCP di OAM (`memory_write`, `memory_edit`, `memory_append`).
  - **Antigravity e Codex**: routine pre-scrittura con `refcheck.py` (`.memo/scripts/` dell'hub)
    su regole, `--diff`, `--text` e `--oam ai-memory`, più `.githooks/` attivi.
  - **Agenti senza script**: applicano il nucleo anti-errore di questa sezione prima di scrivere.
- **Autonomia e cancello**: **Claude Code** e **Antigravity** hanno la stessa autonomia operativa
  (conferma solo su richieste ambigue, esito incerto, modifiche strutturali/estetiche non ordinate
  e main release); gli altri agenti chiedono prima di modificare. Ogni commit include `Agent: <nome>`
  e il lavoro su più passi si registra prima nel brief o nella consegna OAM.

<!-- core:end -->

## 🧭 Il nucleo di `earthsea`

- ⚠️ **Sito concluso**: non si aggiungono funzioni né contenuti; si interviene solo per correggere
  errori, con una modifica minima, e per questo si legge prima il backup delle regole in `tools`
  (`archive/projects/Terramare/Rules.md`). Le regole non vivono più in OAM.
- **Che cos'è**: 'I Grandi di Terramare', la classifica dei personaggi del ciclo di Terramare, pubblicata da Pages su <https://roccobot.github.io/earthsea/>; ramo
  principale `main`. Il motore è lo stesso di 'I Grandi di Arda' (`Roccobot/arda`): un
  errore del funzionamento comune si corregge nei due siti. `Rules.md` elenca solo i titoli delle
  sezioni archiviate.
- **Si modificano i sorgenti** `index.src.html` e `admin.src.js`: `index.html`, `app.js` e
  `admin.js` li genera l'Action `earthsea-minify.yml`.
- **Nessun segreto nel client**: la parola d'ordine admin e il `GITHUB_PAT` vivono solo come secret
  del Worker di amministrazione (`worker/`), che ha le sue regole in
  `archive/projects/Terramare/Worker-rules.md` di `tools`.
- **Fatti e versione**: i fatti si verificano sul canone archiviato in `archive/canons/Earthsea.md`
  di `tools`, e le scelte editoriali del backup vincono sul canone; la versione è `var datiVersion`
  in testa a `dati.js`, col badge di `index.src.html` allineato, e la pubblicazione si verifica su
  `https://roccobot.github.io/earthsea/dati.js` con `Cache-Control: no-cache`.
