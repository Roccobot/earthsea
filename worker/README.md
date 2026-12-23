# Proxy admin di 'I Grandi di Terramare'

Worker **separato** da quello di Arda (che vive in `worker/` del repo `Roccobot/arda`), con
secret e Durable Object propri.
La separazione è la salvaguardia: il Worker di Arda ha il percorso di scrittura
cablato sul `dati.js` di Arda, quindi puntare Terramare al suo URL avrebbe committato
queste voci **sopra il dataset di Arda**, senza un errore da nessuna parte.

Il browser manda la parola d'ordine al Worker; il Worker la valida lato server e, solo
se corretta, committa su GitHub col PAT custodito come secret. Nel sorgente pubblico
del sito non c'è alcuna credenziale.

## Come è configurato in dashboard

Il codice vive in `worker/` di questo repo dal 2026-09-26 (prima era in `proxy/earthsea/`
del repo `Roccobot/roccobot.github.io`), e la Git integration lo ridistribuisce da sé. Le
impostazioni che contano, tutte in dashboard Cloudflare perché richiedono l'accesso
all'account:

1. **La Git integration**: repo `Roccobot/earthsea`, ramo `main`, **root directory
   `worker`**, e **percorsi osservati limitati a `worker/*`** (Settings -> Build -> Build
   watch paths). ⚠️ Senza quel filtro ogni salvataggio admin, che è un commit in questo
   stesso repo, ricostruirebbe il Worker.
2. **I due secret**, in Settings -> Variables and Secrets, di tipo *Secret*:
   - `GITHUB_PAT`: PAT fine-grained di GitHub, scope minimo (Repository access: solo
     `roccobot/earthsea`; Permissions -> Repository -> **Contents: Read and write**).
   - `ADMIN_PASSWORD`: la parola d'ordine admin di Terramare. Può essere diversa da
     quella di Arda: è uno dei motivi per cui i Worker sono due.
3. **Verificare che sia vivo**, con un GET dal browser o da riga di comando:
   ```
   curl https://earthsea-admin-proxy.roccobot-b90.workers.dev/
   ```
   Deve rispondere
   `{"ok":false,"error":"method","rev":N,"rl":true,"site":"earthsea","pw":true,"pat":true}`.
   - `site` dice **quale** dei due Worker hai davanti: è la verifica che conta, perché
     i due sono gemelli e l'URL si sbaglia facilmente.
   - **`pw` e `pat` dicono se i due secret ci sono.** Sono la riga da guardare dopo aver
     impostato i secret: se uno dei due è `false`, quel secret non è arrivato al Worker.
     Sono booleani e basta: non espongono nulla del valore.
   - `rl:true` significa che il Durable Object del rate limiting è agganciato.
   - `rev` è la revisione del codice attiva: è l'unico modo di sapere se una
     ridistribuzione via Git è arrivata in produzione.

4. **La prova della serratura**, che vale più di tutte le altre:
   ```
   curl -X POST -H 'Content-Type: application/json' \
     -d '{"action":"auth","password":""}' \
     https://earthsea-admin-proxy.roccobot-b90.workers.dev/
   ```
   Deve rispondere **`{"ok":false,"error":"auth"}`**.
   - ⚠️⚠️ Se rispondesse `{"ok":true}`, l'area admin sarebbe **aperta a chiunque**: è
     successo davvero il 2026-08-23, col secret non ancora impostato e la `rev` 1 che
     confrontava due stringhe vuote trovandole uguali. Dalla `rev` 2 quel caso risponde
     `no-admin-password` e non apre più niente, ma la prova va rifatta lo stesso a ogni
     riconfigurazione dei secret: costa una riga e guarda il comportamento vero.

⚠️ Finché i secret non ci sono, lo sblocco admin risponde `no-admin-password` e il
salvataggio `no-github-pat`.

## Da quale file parte un salvataggio

Il sito manda sempre l'elenco intero delle voci, quindi una pagina coi dati vecchi (una scheda
rimasta aperta, o una pagina ricaricata mentre la cache dà ancora il file di prima) cancellerebbe il
salvataggio precedente senza un errore. Per questo ogni `commit` dichiara in **`baseSha`** lo SHA del
`dati.js` da cui la pagina è partita, e il Worker scrive solo se è quello del file nel repo.

- Se il file è cambiato risponde `409` con `stale`, e la pagina dice di copiare i testi non salvati e
  di ricaricare. Senza `baseSha` risponde `409` con un messaggio leggibile, perché quella è una
  pagina aperta prima di questo controllo e mostra l'errore così com'è.
- Si confronta lo SHA e non la versione, perché i salvataggi di ordine, colori ed effetti
  (`keepVersion`) non la alzano.
- `auth` e `commit` restituiscono lo **`sha`** corrente: dal primo la pagina sa allo sblocco se i suoi
  dati sono vecchi, dal secondo prende la base del salvataggio dopo.

## In alternativa, da riga di comando

```bash
npm install -g wrangler
wrangler login
cd worker
wrangler secret put GITHUB_PAT
wrangler secret put ADMIN_PASSWORD
wrangler deploy
```

Il deploy manuale resta un ripiego: la via normale è la Git integration, come per
l'altro Worker.

## Il banco di prova

`test-rewrite.mjs` esercita la funzione che riscrive `dati.js` sul file **vero**,
in locale e senza toccare niente. Lo prende dalla radice di questo repo, oppure dal
percorso passato come argomento:

```bash
node worker/test-rewrite.mjs [percorso di dati.js]
```

Va lanciato **prima di ogni modifica** a `rewriteDatiFile`, perché l'unico altro modo
di provarla sarebbe un salvataggio in produzione, cioè sul file che quella funzione
esiste per non rovinare. Controlla che i 28 commenti di `dati.js` sopravvivano, che un
salvataggio ordinario cambi **solo** la riga della versione, che il risultato sia
JavaScript valido, che un testo col segno del dollaro arrivi com'è, e che una
riscrittura senza le sue ancore venga **rifiutata** invece di produrre un file mezzo
fatto.

## Dopo un ricollegamento della Git integration

⚠️ **Ricollegare il repo in dashboard NON avvia una build** (misurato il 2026-09-26, spostando i
due Worker nei repo dei loro siti): la spia `rev` resta quella di prima finché non arriva un
push che tocca `worker/`, oppure finché non si avvia una build a mano dalla scheda delle build.
La verifica è sempre la spia: un GET al Worker deve mostrare il `rev` del codice appena
pubblicato. ⚠️ **Il push deve arrivare DOPO il ricollegamento**: su questo Worker il primo è
arrivato prima che la Git integration puntasse a questo repo, e Cloudflare non l'ha costruito;
su quello di Arda, ricollegato in tempo, il secondo push è bastato. L'avviso *logpush is not enabled for this account* che la pagina delle impostazioni
mostra a ogni apertura riguarda l'esportazione dei log, a pagamento, e non c'entra.
