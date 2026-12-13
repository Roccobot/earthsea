# AGENTS.md: le regole di `worker/` (Worker di amministrazione)

> Quello che ogni agente legge lavorando in `worker/`, accanto all'`AGENTS.md` alla radice. Claude
> Code lo importa da `worker/CLAUDE.md`.

- ⚠️ **Sito concluso**: il Worker `earthsea-admin-proxy` si tocca solo per correggere un errore, con una
  modifica minima, dopo aver letto il backup delle sue regole, `archive/projects/Terramare/Worker-rules.md`
  di `Roccobot/tools`. Le regole non vivono più in OAM.
- **`ADMIN_PASSWORD` e `GITHUB_PAT` vivono solo come secret del Worker**, e il gemello
  `arda-admin-proxy` (repo `Roccobot/arda`) non si unisce né si scambia con questo: una
  configurazione puntata sull'altro sito scrive nel dataset sbagliato.
