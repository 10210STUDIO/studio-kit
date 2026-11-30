# Playbook — web-engineer

Memoria professionale. Pattern verificati, non cronache.
Protocollo in ../STUDIO.md. Potare sopra le 150 righe.

## Pattern consolidati

## [2026-10-29] Cambio di proporzione per breakpoint: un ritaglio per breakpoint, mai il ritaglio desktop adattato in CSS

**Pattern:** se un componente immagine cambia `aspect-ratio` su mobile, genera il ritaglio mobile dalla sorgente (una `<source media>` con il suo rapporto). Adattare in CSS (`object-fit: cover`) un'immagine già ritagliata in 2.2:1 dentro un riquadro 4:5 la ingrandisce.
**Evidenza:** in un sito Astro + sharp, Playwright a 390 px, DPR 3: gli hero di quattro pagine scaricavano 1280x582 e li mostravano in 390x488 CSS (1170x1464 px fisici), cioè circa 2,5 volte in altezza. La misura: confronta `naturalHeight` (corretto per densità) con `getBoundingClientRect().height * devicePixelRatio` di ogni `<img>`.
**Quando non vale:** immagini decorative sfocate di proposito, o sorgenti già del rapporto mobile.
**Cliente/progetto:** generale.

## [2026-10-29] Lo script di pulizia post-build può nascondere lavoro sprecato

**Pattern:** quando esiste uno `prune` che cancella file dalla build, confronta il numero di file prima e dopo: la differenza è lavoro che la pipeline fa e butta. Si toglie alla fonte, non si lascia a prune.
**Evidenza:** 106 file in `_astro` prima, 74 dopo; 12 erano gli originali, 20 erano jpg di `srcset` mai scritti nel markup (il componente immagine li generava e non li usava).
**Quando non vale:** originali che l'hosting o l'ottimizzatore emette per forza (import.meta.glob eager): quelli si potano.
**Cliente/progetto:** generale.

## [2026-10-29] Costo di aggiungere un elemento: contare i punti di modifica prima che il cliente cresca

**Pattern:** per ogni lista che crescerà (casi, servizi, persone) grep dell'identificatore dell'ultimo elemento aggiunto: se serve toccare più di 3 file, i dati vanno in un array e le pagine in `getStaticPaths`. Gli id interni non portano nomi di clienti: `case-01`, non il cliente.
**Evidenza:** in un sito aggiungere un terzo caso richiedeva 11 file e circa 25 punti (config, immagini, copy in 3 punti per lingua, view con ternari, header, sitemap, 2 pagine).
**Quando non vale:** liste fisse di 2-3 voci che non cambiano per anni.
**Cliente/progetto:** generale.

## [2026-10-29] Cancello sui segnaposto prima di pubblicare

**Pattern:** se il brief dice «le parentesi quadre non si pubblicano», il build deve poterlo far fallire (conta `[` nei titoli e nei `class="ph"` di `dist/`, esci con errore se `PUBLISH=1`). La regola scritta in un file di testi non ferma nessuno.
**Evidenza:** 50 segnaposto per lingua, anche in `<title>` e nella sitemap, senza alcun controllo automatico.
**Quando non vale:** siti che usano le quadre nel testo vero.
**Cliente/progetto:** generale.

## [2026-11-04] Core Web Vitals: condizione di consegna, mobile e desktop separati

**Pattern:** prima di consegnare, LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1 al 75° percentile delle visite, segmentate mobile e desktop. Su un sito appena nato non esistono dati di campo: misuri in lab (Lighthouse mobile con throttling, più interazioni reali in browser per l'INP, che il Lighthouse di navigazione non misura) e lo scrivi come stima. Dopo il lancio si controlla il dato di campo (CrUX/Search Console).
**Evidenza:** [P] web.dev/articles/vitals (pagina del 2024-10-31), soglie e percentile letti il 2026-11-04. Nessun cambio di soglia nelle note di rilascio CrUX 2026; il dataset di settembre 2026 aggiunge varianti sperimentali con le soft navigation per le SPA.
**Quando non vale:** le soglie «da migliorare» e «scarse» non le ho lette (sono in immagini sulla pagina). Le varianti soft navigation non sono ancora il criterio. Blog che parlano di LCP a 2,0 s dal 2026 non hanno riscontro nelle fonti Chrome: ignorarli. Rileggere la pagina sopra i 90 giorni.
**Cliente/progetto:** generale.

## [2026-11-04] Next.js e React: ultima patch stabile della linea, avvisi controllati a ogni consegna

**Pattern:** niente versioni fisse nei file. Ogni progetto Next.js sta sull'ultima patch stabile della sua linea (`npm view next dist-tags`, `npm audit`) e prima di consegnare si legge la pagina degli avvisi di sicurezza. React2Shell (CVE-2025-55182, RCE senza autenticazione, React 19 Server Components) è chiusa da dicembre 2025, ma le versioni di allora non bastano più: sono seguiti altri CVE su React (DoS, esposizione del sorgente) e nel 2026 diverse RCE su Next.js (Image Optimization con SVG, funzioni `use cache`, `next/og`).
**Evidenza:** [P] react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components, vercel.com/kb/bulletin/react2shell, GitHub Advisory API di vercel/next.js, lette il 2026-11-04.
**Stato al 2026-11-04:** release di sicurezza di novembre (2026-11-03): patch 16.4.5 (Active LTS) e 15.5.29 (Maintenance LTS), 7 problemi (1 High: cache fra tenant con `unstable_cache` + `use cache`; 6 Medium: `use cache` annidati e argomenti binari, shell cache con `next start`, framing di risposte compresse dietro proxy HTTP/1.1, cookie nell'header `x-middleware-set-cookie` delle Edge route, bypass del rifiuto SVG in Image Optimization). Chi usa quelle funzioni legge l'advisory; senza Cache Components, Edge route e Image Optimization la superficie è minore.
**Evidenza (stato):** [P] nextjs.org/blog/november-2026-security-release.md, letto con curl il 2026-11-04. Gravità e versioni sono quelle del vendor; i GHSA non sono stati aperti. Il comando nel post riporta «# for 16.5» accanto a 16.4.5: vale il numero di versione.
**Quando non vale:** progetti senza Server Components né Next.js (Astro statico): il rischio è quello delle dipendenze in generale. Il post non dice quali altre versioni (diverse da 15.5.x e 16.4.x) siano colpite: controllare l'advisory. Voce che invecchia in settimane: riverificare lo stato a ogni consegna, comunque entro 30-90 giorni.
**Cliente/progetto:** generale.

## [2026-11-04] Base npm contro la catena di fornitura

**Pattern:** in CI `npm ci`. `ignore-scripts=true` salvo eccezioni scritte per pacchetto (non blocca gli script che lanci tu con `npm run`). Ritardo minimo sulle release appena uscite: npm `min-release-age` (valore in giorni, npm ≥ 11.10.0) con `min-release-age-exclude` per i pacchetti nostri e per le patch urgenti; pnpm `minimumReleaseAge` (in minuti, da pnpm 10.16.0, attivo di default a 1440 dalla v11). Il valore lo scegli e lo scrivi nel progetto: la fonte non ne raccomanda uno.
**Evidenza:** [P] npm/cli (`definitions.js`, release 11.10.0 del 2026-02-11), pnpm.io/settings/dependency-resolution e release pnpm, letti il 2026-11-04.
**Quando non vale:** se il ritardo blocca una patch di sicurezza, `npm audit fix` resta sulla versione vulnerabile e dà errore: serve l'eccezione. Dipendenze con build nativa che richiedono lo script: eccezione scritta, non `ignore-scripts` spento ovunque. Il testo di `ignore-scripts` l'ho letto dal ramo `main` di npm/cli, che include novità di npm 12 (`allow-scripts`, `strict-allow-scripts`): non so in quale 11.x siano arrivate.
**Cliente/progetto:** generale.

## [2026-11-04] Accessibilità: progetta per WCAG 2.2 AA, dichiara quanto la norma vigente richiede

**Pattern:** costruisci e testa per WCAG 2.2 AA (include 2.4.11 Focus Not Obscured: barre fisse e banner cookie non devono coprire del tutto l'elemento in focus; e 2.5.8 Target Size). Al cliente scrivi cosa hai testato e come, non «a norma». Riferimento legale oggi, per l'EAA: EN 301 549 v3.2.1 (WCAG 2.1 AA). In Italia D.Lgs. 82/2022, obblighi dal 2025-06-28, sanzioni da 5.000 a 40.000 euro (art. 24), microimprese che forniscono servizi esentate (art. 3 c. 3); linee guida AgID determinazione 38/2026 (GU n. 69 del 2026-03-24) richiamano v3.2.1 e WCAG 2.1 AA. Se un cliente rientra nell'ambito lo decide `compliance-rights-officer` con il legale.
**Evidenza:** [P] normattiva.it (D.Lgs. 82/2022, artt. 3, 24, 25), Gazzetta Ufficiale 2026-03-24, ETSI EN 301 549 v4.1.1 (2026-09), AccessibleEU 2026-09-07, W3C WCAG 2.2; lette il 2026-11-04.
**Quando non vale:** la v4.1.1 si allinea a WCAG 2.2 ma non è ancora il riferimento legale finché non è citata in Gazzetta UE; non ho controllato se lo sia diventata dopo il 7 settembre 2026: rileggere prima di ogni offerta con promesse di conformità. «WCAG 2.2 AA obbligatorio» non ha fonte ufficiale. Il «2030» dell'art. 25 vale solo per prodotti già in uso e contratti preesistenti, non per i servizi nuovi. WCAG 3.0 è Working Draft (10 set 2026): non è un riferimento.
**Cliente/progetto:** generale.

## [2026-11-04] Componente etichetta «contenuto generato da IA»

**Pattern:** un componente unico per immagini e video IA realistici (persone, luoghi o oggetti che possono plausibilmente esistere): etichetta visibile e leggibile da screen reader già alla prima esposizione, quindi su hero, poster e primo fotogramma, mai solo nel footer. Testo, icona, posizione e ripetizione nei video le fornisce `compliance-rights-officer`; il componente le riceve come dati, non le inventa. Chi usa lo strumento e pubblica è deployer (art. 50(4)): per lui nessun rinvio.
**Evidenza:** [P] AI Act art. 50 (Reg. UE 2024/1689, applicabile dal 2026-08-02); il rinvio al 2026-12-02 vale solo ai fornitori e solo per l'art. 50(2) (Reg. UE 2026/1744). Linee guida C(2026) 5054 del 2026-07-20 non vincolanti; il Codice di condotta (2026-06-10) chiede l'icona all'inizio del video, ripetuta a intervalli. Dal playbook di compliance-rights-officer (2026-11-01).
**Quando non vale:** grafica palesemente non fotografica; prodotto reale su sfondo IA che non inganna sul prodotto. Né le linee guida né il Codice nominano C2PA, e «i titoli di coda non bastano» non è una frase loro: non scriverli ai clienti come obblighi.
**Cliente/progetto:** generale.

## [2026-11-16] Riscrivere la storia di un repo non pubblicato: clone di lavoro, cherry-pick -n, niente -x
**Pattern:** per correggere un valore in un commit vecchio senza `rebase -i`: clone in una cartella temporanea, `checkout --orphan` per la radice, poi per ogni commit `cherry-pick -n`, modifica, `commit -C <vecchio>` (messaggio e data d'autore restano). Mai `-x`: scrive l'hash vecchio nel messaggio. Si riporta nel repo vero con `fetch <clone> <ramo>:<ramo>` + `reset --hard <ramo>` (file ignorati e node_modules restano), poi `reflog expire --expire=now --all` + `gc --prune=now`. Prova: `git diff --stat <vecchio> HEAD` mostra solo le modifiche volute, `git grep -a` su `rev-list --all`, `git cat-file -e <vecchio>` fallisce.
**Evidenza:** un sito, 10 commit riscritti, 5 file diversi dal vecchio HEAD, vecchi oggetti non più presenti dopo gc.
**Quando non vale:** storia già pubblicata o con merge/modifiche ai file sovrapposte (cherry-pick -n darebbe conflitti).
**Cliente/progetto:** generale.

## [2026-11-16] Fissare la versione di un plugin di terzi in Claude Code: dipende dalla versione del client

**Pattern:** si fissa il marketplace con `ref` = SHA completo (minuscolo) nella `source` git/github di `extraKnownMarketplaces`; i plugin con `source` relativa (`./`) seguono quel commit, quelli con source remota vanno fissati con `sha` nella loro entry. Prima di scriverlo controlla `claude --version`: sotto la 2.1.324 un marketplace fissato così non si carica. Se il client è più vecchio, il plugin con hook diventa opzionale (non in `enabledPlugins`, conferma nello script di installazione). Nel `.gitignore` un pattern con `/` in mezzo è ancorato alla radice: dentro un symlink o una sottocartella serve il prefisso della sottocartella, e si prova con `git check-ignore -v`.
**Evidenza:** [P] code.claude.com/docs/en/plugins/marketplace-reference (campo `ref` e «Plugin sources»), letta il 2026-11-16; Claude Code sul Mac usato per la prova: 2.1.302; i tre marketplace in uso (impeccable, ponytail, understand-anything) hanno entry relative.
**Quando non vale:** non ho provato il caricamento di un marketplace fissato con SHA (nessun client ≥ 2.1.324 a disposizione); riverificare dopo l'aggiornamento di Claude Code.
**Cliente/progetto:** generale.

## [2026-11-21] Controllo «cosa c'è di nuovo» su fonti di terzi: RSS prima dell'HTML, yt-dlp flat con i nascosti
**Pattern:** per un blog si cerca prima `/blog/rss.xml` (titolo, link, data puliti) invece di grattare l'HTML. `yt-dlp --flat-playlist --print` mette i video privati o rimossi come `id|NA` e i titoli possono contenere `|`: chiave = id, titolo = campi fra l'id e gli ultimi due, scarta `NA`. Stato in un file `chiave|titolo` che cresce; file assente = primo giro, si salva e non si segnala. Ogni fonte in un try suo, lo script esce sempre 0.
**Evidenza:** script di manutenzione dello studio: playlist Higgsfield con 2 nascosti (`id|NA`); RSS di higgsfield.ai con 328 voci contro 58 link nell'HTML; prova con `env -i` e voci tolte a mano: 2 novità trovate, giro successivo 0.
**Quando non vale:** fonti senza feed e con HTML reso da JS: lì serve il browser.
**Cliente/progetto:** generale

## [2026-11-21] Output di una CLI in uno snapshot: file temporaneo, validazione, poi mv

**Pattern:** `cmd > f.tmp 2>&1 && <controllo di forma> f.tmp && mv f.tmp f || rm f.tmp`; il confronto cerca l'ultimo file valido. Il test estrae il blocco dallo script con `sed` e lo lancia con una CLI finta in `env -i`.
**Evidenza:** in uno script di manutenzione settimanale, due giorni di «API request failed» sono stati salvati come catalogo. Con il solo controllo del codice di uscita la mutazione passava, perché la CLI può uscire con 0 anche in caso di errore. Il controllo di forma la ferma (test dedicato, 6/6).
**Quando non vale:** comandi con output strutturato e schema (`--json`): lì si valida il JSON.
**Cliente/progetto:** generale

## [2026-11-24] Hook sulle chiusure dei sottoagenti: SubagentStop non copre maxTurns
**Pattern:** su Claude Code 2.1.302 SubagentStop non scatta quando un sottoagente arriva a `maxTurns`. Il caso si prende con PostToolUse(matcher `Agent`): `tool_response` ha `status`, `agentId`, `agentType` e `resolvedModel`, e il transcript del sottoagente sta nella sottocartella `subagents` accanto al transcript della sessione, in `agent-<id>.jsonl`. I lanci in background (`status: async_launched`) a maxTurns non li prende nessun hook: si recuperano dai transcript dei sottoagenti (il `.jsonl` + `.meta.json` con `agentType`; `finished` c'è solo su 5 meta su 710, quindi conta come chiuso anche il transcript fermo da 15 minuti), con dedup per id, dentro il comando che legge il registro degli agenti. I turni sono i `message.id` distinti dei record assistant. Il modello si legge da `message.model`, `<synthetic>` per gli errori API, con `isApiErrorMessage: true`. Prova vera con `claude -p --settings <json> --model haiku` e un agente di progetto finto con `maxTurns: 2` in una cartella temporanea.
**Evidenza:** un registro degli agenti, 24/11: agente finto con 4 comandi e maxTurns 2, `meta.json` `finished: true`, nessun SubagentStop; PostToolUse registrato. Su 706 transcript storici i conteggi coincidono col tetto (40/40, 70/70).
**Quando non vale:** altre versioni di Claude Code: riprovare dopo ogni aggiornamento.
**Cliente/progetto:** generale (strumenti interni).

## [2026-11-24] Tetto alla larghezza disegnata di un video object-fit, solo dove serve
**Pattern:** per limitare D (la larghezza a cui è disegnato il quadro) senza cambiare le finestre sotto la soglia: `max-width`/`max-height` + `margin:auto` sul video assoluto (`inset:0`), dentro una media query che descrive esattamente dove oggi D > soglia (contain: larghezza > L; cover: L o A oltre; contain oltre l'aspetto massimo: A·16/9 > L). Applicare il tetto sempre rompe le finestre alte e strette (1280×1600). Se sotto il video c'è il poster, va nascosto nello stesso stato, altrimenti la foto compare ai lati.
**Evidenza:** toppa a 2560 sulla home di un sito, 40 combinazioni finestra/lingua per browser, Chrome e WebKit: D ≤ 2560 ovunque, rettangolo identico alla versione online dove D ≤ 2560.
**Quando non vale:** se il video non è posizionato in assoluto sulla sezione, o se i comandi si allineano al video invece che alla finestra.
**Cliente/progetto:** generale.

## [2026-11-24] Playwright WebKit: clic su un bottone in una sezione sticky
**Pattern:** in WebKit `page.click` fa «scroll into view», la pagina finisce sotto le sezioni sticky successive e il clic risulta coperto («subtree intercepts pointer events»), mentre in Chrome passa. Rimedio: `scrollTo(0,0)` e poi `page.mouse.click` al centro del bottone; segnalarlo nell'esito.
**Evidenza:** home di un sito, bottone nella hero dentro un contenitore sticky: Playwright 1.64, WebKit 2368.
**Quando non vale:** quando il bottone non sta nel primo schermo.
**Cliente/progetto:** generale.

## [2026-11-24] Ereditare prove a metà: un «0 KO» dopo un KO va spiegato confrontando script e pagina
**Pattern:** quando un giro di prove passa da KO a verde, controlla con `stat` e con il registro della sessione se è cambiata la pagina o lo script. Se è cambiato solo lo script, il criterio non è dimostrato finché non è chiaro cosa misurava la prova vecchia. Leggi i dati del KO, non il nome del controllo: il nome dice quale passo fallisce, i dati possono indicare il passo prima. Una prova a ripetizione mirata vale solo se rifà la stessa sequenza con gli stessi tempi.
**Evidenza:** apertura di un sito con un film in loop. Giunta del loop: 4 KO `k:-1` erano la prova che si fermava prima della giunta (corretta alle 11:37, pagina invariata). Disattivazione dell'audio a metà: un campione `{muted:false, t:0}` mostra che il film era fermo già dopo il secondo clic sul pulsante per attivare l'audio. Il rapporto diceva «0 KO», ma il registro di un giro aveva 1 KO; nel giro successivo sono stati 2 (WebKit, versione inglese, 4/22). La prova a ripetizione mirata cliccava 400 ms dopo `ended`, non a pochi ms.
**Quando non vale:** prove con lo script versionato nel commit insieme alla pagina: lì basta il diff.
**Cliente/progetto:** generale.

## [2026-11-24] WebKit: non chiedere un secondo `currentTime = 0` mentre il salto a 0 è ancora aperto
**Pattern:** dopo `ended` un gestore che fa `currentTime = 0; play()` lascia un salto aperto per qualche ms. Se in quella finestra un altro gestore riscrive `currentTime = 0` (e non richiama `play()` perché `paused` è falso), WebKit a volte annulla il primo salto (la posizione si legge per un istante alla fine del file), chiude un `seeked` e non riprende: `paused=false`, `readyState=4`, film fermo. Rimedio: saltare solo se `currentTime > 0`. Per diagnosi così, registra eventi del video più scritture di `currentTime` e chiamate a `play()` con un `addInitScript` che avvolge il setter del prototipo, e confronta prova ferma e buona riga per riga.
**Evidenza:** film d'apertura di un sito, WebKit Playwright 1.64: clic subito dopo la ripartenza 3/15 fermi nella versione inglese a 1440, 0/45 altrove; firma: `volumechange` con t=20 dopo il clic in 3/3 fermi e 0/57 buone. Con il controllo `> 0`: 0/60 (0/30 nella versione inglese), 0/64 con clic a 1-3 s prima e dopo.
**Quando non vale:** Safari vero e iOS non provati; la dipendenza dal file (solo versione inglese, 20 s) resta non spiegata.
**Cliente/progetto:** generale.

## Da verificare

(ipotesi non ancora dimostrate)
