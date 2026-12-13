# AGENTS.md: le regole di `Roccobot/earthsea`

> **Cos'è questo file.** Quello che ogni agente legge all'avvio in questo repo: Codex lo legge
> da sé, Claude Code lo importa da `CLAUDE.md`. Contiene due blocchi: il
> **nucleo universale**, copiato da `rules/Core.md` di `Roccobot/tools` e da modificare solo là,
> e il **nucleo del repo**, cioè le sue regole in una riga col rimando a `Rules.md`, che ne dà il
> testo completo e il perché.
> ⚠️ **`Rules.md` non si carica da sé, su nessuna piattaforma** (dal 2026-10-10): si legge per
> intero prima di lavorare su una cosa di cui parla, e le righe qui sotto dicono in quale sezione.

<!-- core:begin (generated from rules/Core.md: edit there, never here) -->

# Core.md: cartello d'avvio e salvagente universale

> **Versione**: 3.44
>
> **Cos'è questo file.** L'ingresso snello che ogni agente riceve in `AGENTS.md` tramite
> `core-sync`: indirizza alla fonte unica delle regole in **One AI Memory (OAM)** e conserva solo
> il salvagente non derogabile nel caso raro in cui OAM sia irraggiungibile. Si modifica **qui**
> (`Roccobot/tools/rules/Core.md`), mai negli `AGENTS.md` dei repo, e la sua copia in OAM
> (`regole-condivise/nucleo.md`) si allinea nello stesso giro.

## 📜 Niente cronistoria nei file di regole

- **I file di regole e la documentazione operativa dei progetti dicono come stanno le cose adesso
  e perché, in poche righe.** Niente date di rilascio, storia delle versioni, formule come `fino
  al` o `dalla`, racconto di chi ha chiesto che cosa e quando, sigle di scelte, bug superati, e
  niente versioni di siti, app o script.
- **Un dato che cambia non si scrive: si dice dove si legge** (lo script, la configurazione, il
  manifest). Un valore normativo vive una volta sola, nella fonte che lo stabilisce; i documenti a
  uso interno riportano solo i numeri che servono alla loro funzione.
- **La storia vive in git, in `rules/Changelog.md` e in `docs/Removed.md`**; le copie storiche in
  `archive/` di `tools` si consultano quando servono e restano fuori dalle letture di avvio.

## 🧭 Avvio obbligatorio (One AI Memory)

- L'utente è **Rocco Casadei, a.k.a. Roccobot**: graphic designer e fotografo, con nozioni di
  sviluppo ma non programmatore. In chat gli si dà del **tu**.
- **Fonte unica delle regole**: One AI Memory (`https://one-ai-memory.roccobot-b90.workers.dev/mcp`).
  Prima di toccare un repo chiama `memory_context` con `project` uguale al nome del repository,
  leggi la scheda `progetti/<repo>.md` e apri con `memory_read` le note integrali pertinenti
  ([Mappa delle regole](https://one-ai-memory.roccobot-b90.workers.dev/memory/regole-condivise/dove-trovare-le-regole.md),
  guida piattaforme in `avvio-dei-progetti/piattaforme.md`, regole integrali in
  `regole-condivise/universali.md`).
- **Le regole si modificano solo in OAM**: una regola nuova o cambiata va nella sua nota, con
  `memory_edit` e la `version` letta. Fanno eccezione questo nucleo e gli script e le
  configurazioni dei repo. Nei repo dei progetti `Rules.md` è un rimando con i titoli delle
  sezioni; `Rules.md` dell'hub e di `tools` e `rules/Roccobot.md` sono copie generate ogni giorno
  dall'Action `oam-copies` di `tools` e non si toccano: per avere subito una regola in una copia
  si lancia l'Action a mano.
- **Ripiego senza OAM**: se la connessione MCP non è disponibile, usa le copie generate (anche
  via `rules-proxy`) e i file del repo, e segnalalo. Il brief trans-repo vive in
  `Roccobot/tools/.memo/LATEST.md`; un progetto con una nota in `consegne/` di OAM tiene lì la sua
  consegna.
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

- **Che cos'è**: 'I Grandi di Terramare', la classifica dei personaggi del ciclo di Terramare,
  pubblicata da Pages su <https://roccobot.github.io/earthsea/>. Il motore è una **copia
  adattata** di 'I Grandi di Arda', e i commenti che parlano di Tolkien si toccano solo quando si
  tocca quel codice (`Rules.md` § '🧹 Residui del motore di provenienza (debito dichiarato)').
- **Il nucleo del funzionamento è lo stesso di 'I Grandi di Arda'** (regola dell'utente): cambiano
  lore e design, e una modifica al funzionamento si porta sull'altro sito nello stesso giro
  (`Rules.md` § '🪞 Il nucleo del funzionamento è lo stesso del sito gemello').
- **La lista si disegna a tratti mentre si scorre** (dalla `2.95`), e la lista intera la disegna
  `disegnaTutto` (salto in fondo, `Cmd`/`Ctrl`+`F`, `?d=full`, riordino, admin); un banco che misura la
  lista intera usa `?d=full` (`Rules.md` § '📜 Le card nascono mentre si scorre: il disegno A TRATTI').
- **Ramo principale `main`**; le regole trasversali vivono nell'hub, e il flusso dati (`dati.js`
  e il Worker) è una modifica pesante, da concordare prima (il `Rules.md` dell'hub § '🌿 Branch,
  allineamento e push').
- **Si modificano `index.src.html` e `admin.src.js`**: `index.html`, `app.js` e `admin.js` li
  genera l'Action `earthsea-minify.yml`, e una modifica fatta là la cancella il build dopo
  (`Rules.md` § '⚠️⚠️⚠️ SI MODIFICANO `index.src.html` E `admin.src.js`: `index.html` E
  `admin.js` SONO GENERATI').
- **Versione SlimVer, fonte unica `var datiVersion` in `dati.js`**, col badge di
  `index.src.html` come ripiego allineato; si verifica su
  <https://roccobot.github.io/earthsea/dati.js> (`Rules.md` § '🔢 Versione'). L'editor admin
  bumpa `+0,01` sui soli salvataggi dei testi (`Rules.md` § '🔢 Chi bumpa la versione: i soli
  CONTENUTI').
- **Il Worker di questo sito non si scambia con quello di Arda**, o le voci di Terramare finiscono
  sul dataset di Arda senza errori; i commenti di `dati.js` si conservano, e una riga riscritta si
  prova col comando di quella sezione (`Rules.md` § '🔐 Il proxy admin è SUO, e la separazione è
  la salvaguardia').
- **Il dataset è dell'utente**: le divergenze fra i suoi dati e le fonti non si correggono
  d'ufficio, si chiedono **una per una** e senza cercare una regola generale. Le posizioni chieste
  nella forma *X dopo Y* si applicano per nome, mai per indice, e la classifica si conta in
  pagina, dove gli apocrifi hanno una numerazione propria (`Rules.md` § '⚠️⚠️ Stato: lo
  Schedario è IMPORTATO, e il dataset è verificato sulle fonti').
- **Una voce nuova segue l'indice dei passi** (nome, genere provato sull'inglese, origine, badge,
  citazione, posizione), e nasce sempre regolare (`Rules.md` § '🧾 Come nasce una VOCE NUOVA:
  l'indice dei passi').
- **Un animale di una specie nuova entra in `TIPI_ANIMALE` nelle due lingue**, o la sua card
  finisce fra gli uomini senza nessun errore; una classe-etichetta nuova va anche in
  `TYPE_LABEL` (`Rules.md` § '🐈 Gli ANIMALI: una categoria, tante etichette').
- **I badge si assegnano da criteri scritti**: `nomeged`, `arcimago` e `signoredraghi` dai soli
  elenchi del canone o dell'utente, `veronoto` si ricava da `vero_nome` attraverso `haBadge`, e
  `stregone` e `mago` non si assegnano mai insieme (`Rules.md` § '🏅 I badge e il genere' e
  § '✅ I 19 confrontati con Wikipedia').
- **Le citazioni seguono l'edizione 'Frankenstein'**: testo Mondadori coi nomi Nord (`mago`, mai
  `magio`), la più corta fra le valide (`Rules.md` § '📖 Le CITAZIONI nella card: testo
  Mondadori, nomi Nord' e § '🧟 Un testo che nessuna edizione ha, e la ragione per cui va bene').
- **Le due metà del dataset**: l'italiano lo sceglie l'utente, l'inglese si prende dalle fonti.
  Una forma inglese fra i nomi alternativi italiani copre l'altra edizione e non si ripete in
  `nomi_alternativi_en`, e `vero_nome` non ha un gemello `_en` (`Rules.md` § '🌐 Le due metà del
  dataset: l'italiano è dell'utente, l'inglese è mio').
- **Le scelte editoriali dichiarate vincono sulle fonti** (`Tuaho`, alcuni badge, i nomi Nord):
  un audit che le segnala sbaglia, e prima di correggere una forma assente dalle fonti si
  controlla se è una scelta dell'utente (`Rules.md` § '📖 Le CITAZIONI nella card: testo
  Mondadori, nomi Nord').
- **Un censimento sul corpus si chiude sul conto per file**, mai su un `head`, e l'uscita di un
  banco si legge intera (`Rules.md` § '📏 Come si misura il jitter senza farsi ingannare dal
  proprio metro').
- **Anti-jitter**: al cambio lingua niente si muove, né le card né i componenti; si misura a
  Pannello chiuso, col locale `it-IT` e sullo stile calcolato (`Rules.md` § '🪞 L'ANTI-JITTER, e
  perché una misura sola diceva zero mentre l'occhio vedeva muoversi'), e la misura gira a lotti
  (`Rules.md` § '🧮 La misura gira A LOTTI, e le card in vista vengono prima').
- **Pannello e Console sono due cose**: il Pannello è la modale del FAB coi filtri del
  visitatore, la Console è l'editor admin che salva in `dati.js` per tutti, e una richiesta che
  nomina l'una non si applica all'altra (`Rules.md` § '📍 Segno o parola nella colonna origine, e
  lo decide la CONSOLE').
- **Un elenco scritto a mano dimentica i campi nati dopo** (`TIPI_ANIMALE`, `TYPE_LABEL`,
  `BADGE_ADJUST_UNITS`, i campi della ricerca): chi ne aggiunge uno al motore lo ricava dal
  dataset o da un elenco che il codice usa già (`Rules.md` § '🔍 La ricerca del sito, dal TOCCO
  LUNGO sul FAB').
- **Le chiavi di `localStorage` hanno il prefisso `earthsea-`**, perché l'origine
  `roccobot.github.io` è la stessa di Arda (`Rules.md` § '🗄️ Le chiavi di `localStorage` hanno
  il prefisso `earthsea-`').
- **Il logo vive in due posti**, `FAB_LOGO_D` (un elenco di tracciati) e `icons/Earthsea.svg`, e
  favicon e icone dell'app si rigenerano con `scripts/earthsea-icons.js`, che scrive anche i
  colori del manifest (`Rules.md` § '🔆 Il logo del FAB' e § '🔖 Favicon e icone dell'app
  installabile').
