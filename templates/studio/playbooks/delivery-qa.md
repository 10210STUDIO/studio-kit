# Playbook — delivery-qa

Memoria professionale. Pattern verificati, non cronache.
Protocollo in ../STUDIO.md. Potare sopra le 150 righe.

## Pattern consolidati

## [2026-10-29] Frasi scartate: grep sul deliverable e sulle fonti a monte

**Pattern:** il cliente a volte scarta una frase che resta "attiva" nei documenti sorgente (verbale, messaggi, tono di voce, posizionamento). Ogni deliverable derivato la ripesca. Va fatto un grep di ogni frase scartata sia nel deliverable sia nelle fonti, e va segnalata la fonte ancora attiva come causa.
**Evidenza:** il QA del brand aveva dato OK su "nessuna frase scartata attiva". Poi una tagline scartata è comparsa come H2 del sito, perché era ancora elencata due volte nei messaggi, nel tono di voce e nel posizionamento.
**Quando non vale:** quando la fonte segna la frase come scartata in modo esplicito. Il grep va letto, non solo contato.
**Cliente/progetto:** generale.

## [2026-10-29] Un "[da confermare]" in testa non neutralizza le frasi che seguono

**Pattern:** un prefisso o una nota tra parentesi sopra un paragrafo copre solo sé stessa. Il template rende il resto come testo pieno, e chi toglie la nota lascia il claim inventato. Va controllato frase per frase cosa finisce dentro `[...]` e come lo rende il template, sulla cattura e non nel sorgente.
**Evidenza:** in un sito c'era, per esempio, "[da confermare: risultato] … [risultato inventato]". I paragrafi "What we did" erano in nero serif sotto una sola nota grigia che diceva "tutto il blocco è un'ipotesi".
**Quando non vale:** se il template applica lo stile placeholder all'intero blocco, cosa che va vista sulla cattura.
**Cliente/progetto:** generale.

## [2026-10-29] Immagini AI nei casi cliente = lavoro inventato, anche con il README in regola

**Pattern:** per ogni immagine dentro un caso, OG compresa, si confronta il contenuto reale con didascalia e alt. Un'immagine AI con didascalia specifica del cliente ("the launch poster", "the day of the opening") afferma un lavoro che non esiste. Anche un alt generico come "cover of the case" fa intendere un materiale del cliente.
**Evidenza:** in un caso reale le regole interne vietavano di mostrare immagini AI come lavori per clienti, eppure copertine e gallerie di alcuni casi erano generate; una didascalia non corrispondeva all'immagine.
**Quando non vale:** pagine non di caso con didascalia neutra o dichiarata AI.
**Cliente/progetto:** generale.

## [2026-10-29] L'evidenza può essere più vecchia del sorgente: confronta gli orari

**Pattern:** prima di giudicare sulle catture, si confronta l'orario delle catture con il sorgente del copy e con la build (`stat`). Se il sorgente è più recente, si rifà l'evidenza o si verifica sul `dist/`, perché la cattura non mostra il sito che si consegna.
**Evidenza:** catture delle 14:34–14:37, file dei testi delle 14:40, didascalie diverse tra la cattura e `dist/`.
**Quando non vale:** quando la cattura è generata dalla stessa build in una pipeline unica.
**Cliente/progetto:** generale.

## Pattern ricorrenti (QA di siti)
- Confronta il sito con la pagina del book dedicata al sito, non solo con le regole generali: piè, primo schermo e numero di campi di colore derivano lì.
- Art direction: i `media` dei `<source>` devono coincidere con i breakpoint CSS (768 vs 767 = immagine mobile in cornice desktop a 768 px). Cattura sempre esattamente 768.
- Primo schermo desktop a 1440×900 e 1024×768: verifica che l'H1 sia sopra la piega.
- Form mailto: dopo l'invio serve un messaggio in pagina, altrimenti chi non ha un client di posta non vede nulla. Senza JS: niente `novalidate` nel markup e oggetto nell'action.
- Sito IT con frasi firma in inglese: serve `lang="en"` sull'elemento (WCAG 2.2, criterio 3.1.2, livello AA; W3C, verificato il 2026-11-01). axe non lo segnala.
- Nascondere il marchio con `visibility:hidden` sul link toglie il link alla home anche alla tastiera: nascondi l'immagine, non il link.

## [2026-10-31] Cattura di un'animazione: l'attesa deve superare ritardo + durata massimi

**Pattern:** prima di giudicare menu, titoli a righe o reveal su una cattura, si leggono i token di motion (durata, stagger, delay) e si calcola quando finisce l'ultimo elemento. Se lo script cattura prima, quella cattura è da rifare, non da giudicare.
**Evidenza:** menu catturato a 1,2 s; con apertura 1400 ms, voci a 500 ms + i·140 + 1100 ms e il marchio a ~2,6 s, la cattura mostrava voci 03-04 vuote e il marchio assente, a 320 e 375.
**Quando non vale:** con `prefers-reduced-motion` forzato nella cattura, perché lì i token vanno a 0.
**Cliente/progetto:** generale.

## [2026-10-31] A 320 px la lingua con l'etichetta più lunga fa collidere i comandi flottanti

**Pattern:** i bottoni fissi ancorati a sinistra e a destra si controllano a 320 px nella lingua con l'etichetta più lunga. Un fix di allineamento verificato solo in EN o solo a 375 non basta.
**Evidenza:** per esempio un'etichetta IT lunga («[etichetta lunga]») + «Menu» a 320 px che si toccano senza spazio, mentre in EN e a 375 sono separati.
**Quando non vale:** quando i comandi vanno a capo o si accorciano con una media query sotto i 360 px.
**Cliente/progetto:** generale.

## [2026-10-31] Catture di overlay animati: confronta l'attesa dello script con le durate CSS

**Pattern:** prima di giudicare menu o overlay su una cattura, si leggono le durate nel CSS di motion (apertura + ritardo ultimo elemento + durata) e si confrontano con il `waitForTimeout` dello script. Se l'attesa è più corta, la cattura è a metà animazione: voci mancanti e strisce scoperte non sono bug, e la cattura va rifatta.
**Evidenza:** script con attesa di 1200 ms, sipario di 1400 ms e voci finite a circa 2,6 s. In cattura c'erano solo 1,5 voci su 4 e 8 px di hero scoperti in alto.
**Quando non vale:** con reduced-motion attivo, o quando l'animazione è più corta dell'attesa.
**Cliente/progetto:** generale.

## [2026-10-31] Campi obbligatori del form contro l'elenco "necessari" dell'informativa

**Pattern:** si confronta l'attributo `required` di ogni campo del form con la frase dell'informativa su quali dati servono. Un campo obbligatorio che l'informativa non elenca rende l'informativa inesatta.
**Evidenza:** Company/Azienda era `required`, ma l'informativa diceva che servono solo nome, email e messaggio.
**Quando non vale:** quando l'informativa elenca tutti i campi obbligatori.
**Cliente/progetto:** generale.

## [2026-10-31] Orizzontale a 343 px: object-position e gallerie con colonne fisse

**Pattern:** in orizzontale su telefono (circa 734×343) si guarda ogni media full-bleed in cerca di volti, loghi o prodotti tagliati: un `object-position: center` che a verticale funziona taglia teste e marchi quando la fascia diventa bassa. Poi si guardano le gallerie: una griglia con larghezze fisse da mobile e `space-between` lascia miniature piccole agli estremi, un vuoto bianco al centro e l'ultima immagine fuori dal margine.
**Evidenza:** volti tagliati agli occhi o al naso nella hero e nei poster, il logo di un cliente tagliato della prima lettera, poster larghi circa 140 px con quello a destra a filo del bordo.
**Quando non vale:** quando il sito blocca l'orientamento, o quando i media hanno un'altezza minima con un crop dedicato per l'orizzontale.
**Cliente/progetto:** generale.

## [2026-10-31] Desktop 1920: container centrato contro header ai bordi, e crop dei poster

**Pattern:** a 1920 si confronta il margine dell'header con quello del contenuto: se il contenuto resta a max-width centrato e l'header resta a 64 px, la pagina sembra due griglie. Poi si controllano le file di poster o di immagini con testo: un crop pensato per 1440 può tagliare titoli e date a 1920.
**Evidenza:** header a 64 px e contenuto a 304 px. Nella home e nell'anteprima del caso successivo i poster laterali tagliavano il nome del cliente e la data dell'evento.
**Quando non vale:** quando l'header usa lo stesso container del contenuto, o quando le immagini non contengono testo.
**Cliente/progetto:** generale.

## [2026-10-31] Didascalie staccate dai numeri grandi

**Pattern:** sotto ogni numero grande si misura la distanza fino alla sua didascalia. Oltre circa 80 px, o se la didascalia finisce in un'altra schermata, il lettore non le legge più insieme.
**Evidenza:** in una pagina caso due numeri grandi stavano a 220–300 px dalle loro didascalie a 1920.
**Quando non vale:** mai.
**Cliente/progetto:** generale.

## [2026-10-31] Reveal che non scatta sul primo schermo: si misura, non si rifà la cattura

**Pattern:** se un testo della hero manca in una cattura, prima di dare la colpa al tempo di attesa si legge nel browser la classe e il `transform` delle righe dopo 5 s, poi dopo uno scroll di 80 px. Se le righe restano spostate finché non si scorre, l'IntersectionObserver non vede l'elemento che sta negli ultimi 100–150 px del primo schermo: il visitatore vede un buco sotto il titolo.
**Evidenza:** a 834×1194 il sottotitolo della hero resta a `translateY(35px)` senza classe `.in` dopo 5 s, e compare solo dopo lo scroll. A 768×1024 sta più in alto e si vede.
**Quando non vale:** quando il reveal parte a tempo e non allo scroll.
**Cliente/progetto:** generale.

## [2026-10-31] Tablet verticale 768–834: colonne strette della griglia a 12 e asset sostituiti

**Pattern:** appena scatta la griglia a 12 colonne, si guardano le colonne di 2–3 span: CTA che vanno a capo, date su quattro righe, liste di tag che iniziano con un separatore orfano. Poi si confronta ogni immagine con la stessa a 656: un asset art-direction che cambia a ≥768 può arrivare a bassa risoluzione o con una cornice nera incorporata.
**Evidenza:** per esempio etichette spezzate su più righe («[parola] / [parola]», «[data] / [stato]»), un poster sfocato e con cornice a 768 e 834, nitido a 656.
**Quando non vale:** sotto 768, o quando le colonne meta passano sotto al titolo fino a circa 1024.
**Cliente/progetto:** generale.

## [2026-11-04] Etichetta AI: l'art. 50 dell'AI Act vale già per chi pubblica

**Pattern:** dal 2 agosto 2026 vale l'art. 50 del Reg. (UE) 2024/1689. Il rinvio al 2 dicembre 2026 (Reg. UE 2026/1744, art. 111(4), GUUE 24.7.2026) riguarda solo i fornitori di sistemi già sul mercato e solo la marcatura dell'art. 50(2): chi usa lo strumento e pubblica deepfake deve già etichettare (art. 50(4)). Per opere evidentemente artistiche, creative o di finzione l'obbligo si limita a dichiarare l'esistenza del contenuto generato «in modo adeguato che non ostacoli la fruizione dell'opera». Il Codice di condotta (10.6.2026, non vincolante) chiede metadati firmati e filigrana, e per i video l'icona all'inizio, ripetuta a intervalli; non nomina C2PA. In QA: un media AI realistico senza etichetta visibile è un rilievo bloccante; forma e sufficienza dell'etichetta le giudica `compliance-rights-officer`.
**Evidenza:** [P] testo AI Act e Reg. 2026/1744 su Cellar; Linee guida C(2026) 5054 del 20.7.2026 (non vincolanti, art. 96(1)(d)); Codice di condotta. Letti il 2026-11-04. «I titoli di coda non bastano» NON è una frase dei documenti: non citarla come norma.
**Quando non vale:** contenuti chiaramente non realistici (il giudizio resta a compliance); il rinvio di dicembre vale per i fornitori dei modelli, non per {{STUDIO}}.
**Cliente/progetto:** generale.

## [2026-11-04] Accessibilità: WCAG 2.1 AA è l'obbligo, WCAG 2.2 AA la progettazione

**Pattern:** il riferimento legale per l'EAA resta EN 301 549 v3.2.1, cioè WCAG 2.1 AA; le linee guida AgID (det. 38/2026 del 4.3.2026, GU n. 69 del 24.3.2026) seguono la v3.2.1. La v4.1.1 (settembre 2026) si basa su WCAG 2.2 ma dà presunzione di conformità solo dopo la citazione in Gazzetta UE. In QA: si boccia sotto 2.1 AA; i criteri nuovi di 2.2 AA (2.4.11 Focus Not Obscured, 2.5.8 Target Size) si segnalano come rilievi di progettazione, e nessun testo per il cliente presenta WCAG 2.2 come obbligo. 2.5.8: target di almeno 24×24 px CSS, salvo spaziatura (cerchio di 24 px centrato che non tocca altri target), controllo equivalente nella pagina, target dentro una frase, dimensione decisa dal browser, presentazione essenziale. WCAG 3.0 è Working Draft (10.9.2026): non è un riferimento.
**Evidenza:** [P] ETSI EN 301 549 v4.1.1 (prefazione), AccessibleEU 7.9.2026, AgID v1.0, W3C WCAG 2.2 (REC 12.12.2024) e Understanding 2.4.11; testo di 2.5.8 letto sulla pagina Understanding del W3C il 2026-11-04.
**Quando non vale:** se la v4.1.1 è stata citata in Gazzetta UE dopo il 7.9.2026 (non controllato); microimprese che forniscono servizi, esentate (D.Lgs. 82/2022, art. 3 c. 3): l'esenzione la valuta compliance, il QA segnala comunque.
**Cliente/progetto:** generale.

## [2026-11-04] Core Web Vitals: soglie al 75° percentile, mobile e desktop separati

**Pattern:** LCP ≤ 2,5 s, INP ≤ 200 ms, CLS ≤ 0,1, al 75° percentile dei caricamenti, mobile e desktop separati. Le varianti con soft navigation per le SPA aggiunte a CrUX (dataset di settembre 2026) sono sperimentali: non sono il criterio. Una misura di laboratorio (Lighthouse) su un sito non ancora online non è il p75 dei visitatori: nel report si scrive come stima di laboratorio.
**Evidenza:** [P] web.dev/articles/vitals (pagina del 31.10.2024), note di rilascio CrUX del 13.10.2026. I blog SEO con «LCP 2,0 s dal 2026» non hanno riscontro nelle fonti Chrome.
**Quando non vale:** deliverable che non sono pagine web (deck, video, PDF).
**Cliente/progetto:** generale.

## [2026-11-04] Claim ambientali: dal 27 settembre 2026 i generici sono vietati

**Pattern:** la Dir. (UE) 2024/825, recepita dal D.Lgs. 20.2.2026 n. 30 (GU n. 56 del 9.3.2026, in vigore dal 24.3.2026), si applica dal 27.9.2026. Vieta i claim ambientali generici («eco-friendly», «green») senza prestazione ambientale eccellente riconosciuta, e i claim sull'intero prodotto o sull'intera attività quando riguardano solo un aspetto. In QA: ogni claim ambientale nel deliverable è un punto da passare a `compliance-rights-officer`, anche se ha una fonte.
**Evidenza:** [P] Cellar 32024L0825 (Allegato I) e Normattiva D.Lgs. 30/2026. Vigilanza AGCM: [S], da una sintesi non riletta sulla fonte.
**Quando non vale:** claim non ambientali (prezzo, primati, confronti): restano nel controllo 2 con `ad-claims-disclosure`.
**Cliente/progetto:** generale.

## [2026-11-04] Comando di pausa video: stato vero in ogni combinazione e in ogni percorso

**Pattern:** quando cambia la condizione che mostra un comando video, provalo con movimento ridotto e con risparmio dati, su touch e con il mouse, in ogni pagina: un comando che compare dove nulla si muove mente sul proprio stato. Poi cerca con grep ogni `.play()` fuori dal modulo che gestisce lo stato: mettere in pausa e poi passare dal player con audio è il percorso che fa ripartire i video.
**Evidenza:** su un sito, in una pagina su touch con movimento ridotto e risparmio dati, compariva «Video: Play» e non partiva nulla, più un errore JS (gli elementi video erano stati tolti dal modulo delle animazioni). A fine video con audio, il codice della home chiamava `v.play()` e il giro muto ripartiva dopo la pausa.
**Quando non vale:** siti con un solo punto che avvia i video e senza varianti per movimento ridotto o risparmio dati.
**Nota di metodo:** `python3 -m http.server` non serve le richieste Range, quindi `currentTime = duration - x` riporta il video quasi all'inizio e `ended` non scatta mai. Per provare la fine di un video lascialo arrivare in fondo da solo, oppure usa un server che supporta Range.
**Cliente/progetto:** generale.

## [2026-11-05] Kit: un file nuovo deve entrare nella tabella di copia, e non rompere ciò che l'aggiornamento deduce
**Pattern:** per ogni file nuovo del kit cerca la riga della tabella di copia dell'installer che lo porta a destinazione (un `chmod` sul file non lo copia). Poi chiediti se la funzione nuova riempie cartelle che l'aggiornamento usa per dedurre le risposte. Gli script che ricavano una sigla dal nome di una cartella vanno provati con un nome di soli caratteri non ASCII e con un simbolo in mezzo («Cognome ★ Città»), accanto a un cliente esistente con la stessa prima parola: `iconv //TRANSLIT` di macOS si ferma al primo carattere che non sa convertire e butta il resto (serve `-c`). Le voci di playbook riscritte da un modello vanno confrontate per contenuto con quelle già nel file: l'aggiornamento confronta solo i titoli.
**Evidenza:** in una versione del kit, uno script per i nuovi clienti era stato reso eseguibile ma mancava dalla tabella, quindi l'hook sarebbe fallito senza errori; lo slug dello studio era dedotto da «l'unica cartella clienti diversa da quella di esempio», condizione che le cartelle progetto facevano saltare; un nome di sole lettere accentate dava una sigla vuota e un percorso con un segmento mancante; una voce di compliance su C2PA ripeteva due voci con titoli diversi. Nella versione successiva, un nome con un simbolo in mezzo veniva accorciato alla prima parola e caricava in silenzio il contesto di un cliente esistente; nomi che iniziavano con un'emoji o con caratteri non latini non facevano nulla.
**Quando non vale:** installer che copiano l'intera cartella dei modelli senza un elenco.
**Cliente/progetto:** generale.

## [2026-11-16] Skill corretta dopo una prova: cerca gli esempi vecchi che insegnano il contrario della regola nuova
**Pattern:** quando una skill aggiunge una regola per chiudere un difetto emerso in prova, per ogni regola nuova cerca in tutti i references la sezione dove l'agente la applicherà davvero (errori, hero, didascalie). Leggi i suoi esempi «giusti»: quelli scritti prima della regola spesso la violano, e l'agente copia l'esempio, non la regola. Controlla anche la provenienza: una regola nata da una sola prova cieca, su un brief inventato, non va scritta come obbligo di checklist senza «(da provare)». Per le «contraddizioni con l'agente», apri anche la skill che l'agente cita: la sua descrizione può essere superata.
**Evidenza:** una skill di copy, 16/11. La regola «comportamenti di sistema tra [ ]» era contraddetta da un esempio «giusto» di microcopy di pagamento nella stessa sezione del file sui canali. La regola su idea e termini nel sottotitolo era contraddetta da un titolo hero con una promessa di consegna, nel «giusto» dell'hero. Il playbook dell'agente di copy diceva «la skill SEO è di terzi, dà un numero fisso», mentre la skill SEO era già dello studio e corretta.
**Ampliata (secondo giro, 16/11):** per una skill pubblica nata dalla diagnosi di un sito dello studio, il grep dei nomi non basta. Cerca nel sorgente del sito le etichette e i giudizi degli esempi «sbagliati». Il lead aveva cambiato i conteggi segnalati da security, ma la sezione della revisione usava ancora le etichette del caso studio del sito e i giudizi vaghi del cliente, cioè il caso di un cliente del sito; al primo giro li avevo mancati anche io. Quando correggi l'agente, apri anche il suo playbook: la frase superata spesso resta lì.
**Ampliata (terzo giro, 16/11):** gli esempi «sbagliato» non bastano. Cerca il caso cliente anche nel testo delle regole (una citazione delle fonti del cliente; il nome di un servizio fra le righe di fattura) e negli esempi «giusto» (stessa forma del risultato). Un confronto automatico su triple di parole non le trova: varianti di preposizione («di» contro «dell'») e coppie di due parole. Fai prima un grep sulle radici delle fonti, dei servizi e dei giudizi del caso del sito. Tieni una copia della skill a ogni giro: senza, non sai dire se un difetto è nuovo o se l'avevi mancato tu.
**Quando non vale:** regole nuove che non hanno sezioni applicative negli altri file.
**Cliente/progetto:** generale.

## [2026-11-30] Stesso pezzo con una sorgente più nitida: «cambiano solo X e Y» si misura per regione, e un tono si descrive con due rapporti
**Pattern:**
- Quando un tratto viene ricostruito da una sorgente nuova (finale al posto della bozza) e i criteri sorvegliano solo alcune zone (pareti), misura il dY per regione anche fuori dai criteri: pavimento, oggetto, quadro intero. Le zone non sorvegliate si spostano con la sorgente, e il messaggio «cambiano due cose» diventa incompleto.
- «Meno verde» si verifica con G/R e G/B, oppure con l'eccesso di G sulla media di R e B. Se scende solo B, il colore va verso l'oliva e non è «meno verde».
- Per abbinare fotogrammi in tratti quasi fermi, la Pearson sulla luma ridotta dà pari (distacchi di 1e-5). Usa il quadro intero passa-alto (luma ridotta meno la sua media mobile): toglie le correzioni morbide e separa i vicini.
**Evidenza:** uno spot, una scena alla quinta revisione, 30/11. Pavimento da +7% a +16% e libro da +3% a +7%, con le pareti entro 2,3 codici. B/R −4,5/−5% contro G/R −2%, eccesso verde invariato (8,15 → 8,05). Abbinamento: striscia centrale 29/34, passa-alto 34/34 con distacco ≥ 0,008. Fatto in circa 24 chiamate.
**Quando non vale:** quando il criterio copre già tutto il quadro (per esempio un ΔE per pixel).
**Cliente/progetto:** generale.

## [2026-11-30] Giro di correzione su un pezzo già sentito: rapporti di lampo nella convenzione di chi li ha scritti, «il resto è uguale» per fotogramma, e il «torno alla versione di prima» va nominato
**Pattern:**
- Un rapporto picco/base di un lampo dipende dal nero: sui codici tv va tolto 16 (o va convertito in pieno campo) prima di dividere. Senza, 0,164 diventa 0,127. Prima di confrontare il tuo numero con quello di chi produce, rifai anche il giro prima: se lo scarto è lo stesso su tutti e due i giri, viene dal metro e non dal file. In quel caso il «margine» dichiarato vale solo col suo metro.
- «Per il resto è come l'hai sentito»: misura il RMS per fotogramma nuovo − vecchio su tutto il pezzo. Le code degli strati abbassati (cassa, sub) passano sotto gli eventi «non toccati» che seguono: qui il tonfo del taglio era 1-2 dB più basso. Prova anche che nessuna finestra da 10 ms sale sopra il vecchio: una stanza aggiunta può farlo.
- Nelle opzioni per il titolare, «torno alla versione di prima» dopo due o tre giri è ambiguo: il ripiego del CD era una versione intermedia che il titolare non aveva mai sentito. Chiedi di nominarla per contenuto, e di dire se il file esiste.
- Il rapporto di QA in una cartella di progetto lo blocca il controllo automatico: scrivilo subito in una cartella temporanea e dillo in prima riga.
**Evidenza:** uno spot, un giro di correzione. Un lampo: 0,2094 per me e 0,2169 per chi fa il motion, nel giro prima 0,2048 contro 0,2122. Sul tratto dopo il taglio da −0,9 a −1,8 dB. Zero finestre più forti. Il ripiego era un mix intermedio. In circa 25 chiamate.
**Quando non vale:** metri già scritti con la convenzione esplicita nel criterio.
**Cliente/progetto:** generale.

## [2026-11-30] Montato «copiato senza ricodifica»: prova la composizione sui fotogrammi decodificati, mai con `select` su rawvideo
**Pattern:** per dire che il tratto A di un montato è la sorgente B, decodifica tutto il file (o usa `trim=start_frame=..:end_frame=..,setpts=PTS-STARTPTS`), conta i fotogrammi ottenuti e confronta ogni fotogramma con una finestra di sorgenti vicine (il migliore deve essere quello dichiarato, con un distacco netto dal secondo). Per lo stream copy vale il framemd5 decodificato: gli hash dei pacchetti possono differire tutti anche quando i pixel sono identici, e allora la frase «pacchetti copiati» della nota va corretta, non creduta.
**Evidenza:** `-vf select=...` con uscita rawvideo, su un mp4, ha riempito di copie del primo fotogramma scelto dal tempo zero: 34 «fotogrammi» tutti uguali e una conclusione falsa (inquadratura «ferma» al pixel). Nello stesso controllo i pacchetti di un tratto del montato erano diversi in 63/63 dalla sorgente, con framemd5 decodificato uguale in 63/63.
**Quando non vale:** quando il file nasce già con `-c copy` dallo stesso contenitore e basta il confronto degli hash dei pacchetti.
**Cliente/progetto:** generale (nato sul montaggio di uno spot per un cliente).

## [2026-11-25] QA del live dopo un carico piccolo: riusa gli script della build cambiando solo la base, ma togli prima i controlli già smentiti
**Pattern:** se il QA della build ha script parametrizzati sulla base (server locale, cartella della build), il QA del live è lo stesso giro con la base `https://…` e la cartella del live scaricata, più intestazioni di cache e md5 finali con l'ora. Prima di rilanciarli, togli o correggi i controlli che il QA della build aveva già dichiarato falsi positivi: altrimenti ricompaiono nel log del live e vanno rispiegati.
**Evidenza:** su un sito, QA del live del 25/11: cinque blocchi di controlli in circa 14 chiamate. Il campionatore dell'indice di uno degli script (che prendeva solo la cima dell'elenco), già sostituito da una versione corretta, ha ridato 1-2 falsi «scarti» per caso.
**Quando non vale:** carichi che cambiano JS o media condivisi: lì servono le prove del comportamento, non solo il riuso.
**Cliente/progetto:** generale (un sito).

## [2026-11-25] «Togli i nomi dal sito»: cerca anche fuori dalla cartella di build, a partire dai link del piè
**Pattern:** quando la domanda è «il nome è sparito da tutto ciò che il sito pubblica», non basta il grep sulla cartella di build (testi, nomi di file, stringhe nei binari). Apri anche le destinazioni dei link propri del piè (GitHub, profili social) e leggi i metadati pubblici: l'autore dei commit, le bio, i membri. Per verificare un indice che segue lo scroll, campiona con la stessa regola dello script della pagina (lì: il centro del testo sotto il padding), non con la cima dell'elenco. Per un'ancora sparita, apri l'URL con hash in un contesto nuovo: una `goto` con solo un hash diverso sulla stessa pagina non ricarica e lascia lo scroll dov'era.
**Evidenza:** un sito da ripulire dai nomi, 25/11. Nella cartella di build restavano solo le due privacy (rappresentante art. 27, volute). Il link GitHub del piè portava però a un repository con 4 commit su 27 firmati con il nome e il cognome del titolare. Il campionatore partito dalla cima dell'elenco dava 1-2 falsi scarti per caso; con la regola dello script, 0.
**Quando non vale:** quando i link del piè puntano solo a pagine interne.
**Cliente/progetto:** generale.

## [2026-11-25] QA live di una home con video: filtra le richieste annullate per browser, e sii pronto a una rete locale che cade
**Pattern:** nel controllo «nessuna risposta ≥ 400» escludi le richieste del media annullate dal browser con la dicitura di ciascun motore: Chromium `net::ERR_ABORTED`, WebKit `cancelled` (Range del video, non errori del server). Fai l'esclusione solo per gli URL dei media. Gli script lunghi sul live devono reggere un `goto` fallito per la rete del Mac (`ERR_NETWORK_CHANGED`, timeout): rilancia solo i casi mancanti, filtrandoli, dopo un `curl` che provi che il server risponde.
**Evidenza:** live della home di un sito: 4 falsi KO «rete» su WebKit, tutti `cancelled` sul video; 2 crash dello script a metà giro mentre il `curl` subito dopo dava la home in 0,17-0,23 s. In circa 25 chiamate.
**Quando non vale:** richieste che non sono media; un errore che si ripete sullo stesso URL.
**Cliente/progetto:** generale.

## [2026-11-25] Conto ancorato al `playing`: un criterio in «secondi di film» resta aperto se il film avanza più lento dell'orologio senza `waiting`
**Pattern:** dopo una correzione che fa partire un conto dal primo `playing`, misura anche la velocità del film fra P e il bersaglio: (ct al bersaglio − ct a P) / (tempo di pagina trascorso), e conta i `waiting`. Su WebKit, sul live, il film può avanzare al 78-96% del tempo reale senza nessun `waiting`: allora né il conto né una regola sul `waiting` chiudono il criterio. Va contato sul `currentTime` oppure va riscritto il criterio. Gli script vecchi che misurano i tempi da T danno falsi KO quando P arriva dopo T: ricalcola da max(T, P) prima di riportare.
**Evidenza:** home di un sito, live 25/11. Barra a P + 4,20-4,22 su WebKit in 4 casi su 4, ma immagine pulita a 12,66-14,41 s di film contro 14,85, con 0 `waiting`. In locale invece tutti i casi erano dentro. In un giro di misure precedente c'erano 5 KO sui tempi, tutti con P dopo T di 0,05-0,17 s. In circa 25 chiamate.
**Quando non vale:** media serviti in locale o già in cache; Chromium, dove a rete normale il film va a tempo reale.
**Cliente/progetto:** generale.

## [2026-11-25] Regola «parti dal primo playing»: misura anche i `waiting` dopo, e verifica che la prova del CD sia possibile
**Pattern:** quando una correzione aggancia un conto al primo `playing`, la domanda vera («mai testo che sparisce sopra un'immagine ferma») si chiude solo se il film poi gira. Su rete lenta conta i `waiting` dopo P e calcola quanta parte della finestra fra la prima sfumatura e lo stato pulito cade dentro un fermo; confronta lo stesso numero sul live. Prima di eseguire una prova scritta dal CD, controllane l'aritmetica: «trattenuto 10 s, a 15 s la barra vale 1» contraddice «la barra parte a P + 4,2». Simula il trattenimento con un rilascio a tempo fisso dall'arrivo, non con un ritardo per richiesta: con due richieste di seguito, il ritardo per richiesta raddoppia P e fa passare una prova che altrimenti fallisce.
**Evidenza:** home di un sito, Slow 4G 1440: correzione conforme (barra a P + 4,20-4,22 in 7 casi su 7), ma il 16:9 da 9,4 MB è fermo 3,9 s su 5,3 della sfumatura (live 4,5 su 5,4). Prova del CD: barra a 0,88-0,93 a 15 s in 5 casi su 5. Il produttore passava perché P era a circa 20 s. In circa 27 chiamate.
**Quando non vale:** file leggero rispetto alla banda (a 390, 3,8 MB: fermo 0-0,3 s).
**Cliente/progetto:** generale.

## [2026-11-25] Prove di locale rifatte sul live: rifai i criteri legati al tempo del film, e una tenuta va rimisurata senza registrazione
**Pattern:** sul live un video può avere `paused = false` ma stare ancora caricando. Un conto che parte da un evento della pagina (per esempio la fine dell'ingresso di un testo) e non dal primo `playing` arriva quindi prima nel film: i tempi della pagina restano giusti, ma il momento del film cambia. Rifai sempre sul live i criteri scritti in «secondi di film», non solo quelli in «secondi di pagina», e leggi `__first` dopo l'attesa, non subito: letto subito dà `null` e sembra un difetto. Prima di riportare un fermo alla giunta misurato con `recordVideo` più `drawImage` per fotogramma, rimisuralo con il solo rVFC: il carico della registrazione gonfia la frequenza.
**Evidenza:** live della home di un sito. Pulita a 13,04 s di film contro i 14,85 attesi (WebKit 1440), con tempi della pagina esatti in 8 casi su 8. Fermo alla giunta sopra 100 ms in 6 casi su 8 con la registrazione, in 1 giunta su 8 senza; in locale 0 su 8. In 42 chiamate.
**Quando non vale:** media già in cache, o un conto che parte da `playing`.
**Cliente/progetto:** generale.

## [2026-11-25] Conto che parte «da un evento della pagina»: su rete lenta misura quando riparte davvero, e prova ogni larghezza (i file cambiano)
**Pattern:** emula la rete via CDP con i valori dei preset di DevTools letti nel sorgente (`NetworkManager.ts`), non a memoria. Registra il `playing`, il primo fotogramma (rVFC) e anche gli eventi del media: un ascoltatore `resize` di pagina in cattura su `window` riceve il `resize` del `<video>` ai metadati, che può far ripartire il conto. L'istante in cui il conto parte davvero si ricava dalla curva della prima sfumatura, non dall'evento che ci si aspetta. Prova a 1440 e a 390: il 16:9 e il 4:5 hanno pesi diversi, quindi esiti opposti.
**Evidenza:** home di un sito live, 25/11, Slow 4G. A 1440 (9,4 MB) i testi sfumano da 2,30 a 2,49 s prima del `playing` (3 su 3). A 390 (3,8 MB) il video parte da 1,51 a 1,53 s prima (6 su 6). La partenza reale del conto coincide con i metadati (±0,015 s), non con l'evento atteso. 15 prove in 6 minuti, circa 20 chiamate.
**Quando non vale:** un conto agganciato al `playing`; media in cache.
**Cliente/progetto:** generale.

## [2026-11-24] Comandi che sfumano con `pointer-events: none`: prova il clic sul punto invisibile col tocco e col mouse, e non fidarti dell'URL
**Pattern:** quando una barra o un bottone sfuma e prende `pointer-events: none`, prova il clic sul punto di ogni comando trasparente in due modi: tocco vero (`hasTouch`) e `mouse.click` (spostamento e clic nello stesso istante). Spesso il movimento toglie la classe, e con lei `pointer-events: none`, subito, mentre l'opacità risale più lentamente: col mouse il clic arriva al comando ancora invisibile. Per dire «non cambia pagina» non bastano gli URL: il link al marchio porta alla stessa pagina e l'email è un `mailto`. Metti un segno in `window` (sparisce se la pagina si ricarica), conta con un listener in cattura i clic arrivati a `.bar a, .bar button`, e controlla se il menu si è aperto.
**Evidenza:** apertura della home di un sito, 24/11: col tocco passa (10/10). Col mouse a 1440 la home si ricarica e il menu si apre (6/6). Un controllo precedente risultava «ok» solo perché l'URL di «/» restava uguale.
**Quando non vale:** comandi che a opacità 0 escono dal flusso o hanno `visibility: hidden`.
**Cliente/progetto:** generale.

## [2026-11-24] File web ricodificato da un master: la griglia si misura contro il master, e i ritagli si scelgono sulla luma da giudicare
**Pattern:** per dire «nessuna griglia di blocchi» misura il salto medio di luma sui bordi a 8 px diviso per il salto dentro il blocco, sul web **e sul master**. Il master H.264 ha già una sua periodicità, quindi il confronto si fa fra i due rapporti, non contro 1. Per giudicare un tratto «scuro medio», scegli il ritaglio sul blocco con più errore fra quelli nella fascia di luma in questione: l'errore massimo del fotogramma cade sulle texture chiare. Poi confronta l'errore per blocco del tratto con la mediana del film intero prima di chiamarlo anomalo. Per il sincrono basta: md5 dei pacchetti audio, md5 del PCM, md5 dei PTS ed edit list uguali al master. Il rapporto di chi produce va confrontato numero per numero: lo SSIM cambia molto a seconda del filtro (ssim di ffmpeg con il croma contro `float_ssim` di libvmaf).
**Evidenza:** una verifica su un file web. Rapporto della griglia: web 1,04/1,07 contro master 1,00/1,09. I due tratti sospetti avevano un p99 per blocco di 2,0-2,2, contro una mediana del massimo per blocco di 4,07 nel film; i dieci blocchi peggiori stavano nelle inquadrature chiare. Lo SSIM del rapporto era 0,9935, il mio 0,9984. Una ricodifica a zone dedicata a quei tratti è stata evitata. Fatto in 23 chiamate.
**Quando non vale:** quando ci sono un ridimensionamento o un cambio di frame rate fra master e web: allora il confronto N/N va riallineato.
**Cliente/progetto:** generale (file web).

## [2026-11-19] Script di deploy zsh: prova il primo lancio su cartella vuota e il rollback con op e rsync che falliscono
**Pattern:** nello stub dello script di caricamento fai sempre tre giri in più:
- il **primo lancio assoluto**, senza la cartella d'invio. In zsh `rm -rf dir/*` su una cartella vuota dà «no matches found» e interrompe tutta la riga `&&`, quindi le sottocartelle non nascono e i `cp` falliscono in silenzio. Il secondo lancio passa e nasconde il difetto;
- il **rollback con `op` che fallisce**: lì il controllo «password vuota» spesso manca, anche quando c'è nel percorso di carico;
- il **rollback con rsync che esce ≠ 0**: se non legge `pipestatus`, stampa «fatto» con codice 0.

Poi fai una mutazione che scambia un file firmato con un altro file firmato e valido. Se passa, lo script non è legato agli md5 controllati dal QA. Per i video C2PA, l'md5 dei flussi si prende con `ffmpeg -map 0:v -c copy -f md5 -` (e `0:a`). Gli originali si scaricano dal live, non dalle copie locali del sito live, che possono essere più vecchie dell'ultimo carico.
**Evidenza:** firma C2PA 19/11: 5 `cp` falliti su 6 al primo giro; rollback «fatto», rc 0, con `SSHPASS=[]` e con rsync rc 12; scambio fra due video firmati di uno spot passato senza STOP. Una copia locale del live aveva le home del 17/11, superate dal live del 18/11. In circa 18 chiamate.
**Nota (ricontrollo, 19/11):** al ricontrollo, la premessa del brief va letta nel codice, non presa per buona. Il lead scriveva «il default ora è WEBM=togli», ma lo script e il file di istruzioni avevano ancora `${WEBM:-tieni}`. Una variante con conseguenze di conformità non deve avere un default: lo script deve fermarsi se la variabile non è esplicita. Per il ramo «rsync ok ma live diverso» del rollback basta un `curl` finto nel PATH, che chiama il `curl` vero e poi aggiunge un byte al file `-o`. Per dire «non è cambiato altro», confronta file per file con la copia di prova del primo giro rimasta nella cartella temporanea. In 11 chiamate.
**Cliente/progetto:** generale (sito).

## [2026-11-19] Toppa su un video con piastra da mediana: misura se la grana è ferma e guarda il bordo dell'oggetto vicino nel primo fotogramma toccato
**Pattern:** quando un frammento viene tolto con un riempimento costruito da una mediana di fotogrammi, misura |ΔY| fra fotogrammi dentro la toppa, sul materiale intorno e nello stesso punto della versione precedente. Se la toppa sta vicino a 0 e l'intorno no, la toppa è ferma: a 480p, con poca luce, di solito non si vede, ma va segnata per il 1080p. Nel primo fotogramma toccato, dove l'oggetto adiacente esce, conta i pixel chiari e poco saturi (V>120, S<60) lungo il suo bordo e confrontali con il fotogramma prima e con quello dopo: è proprio lì che le schegge vengono tolte a metà. Per i doppi ai tagli, confronta il Δ con la versione precedente prima di attribuirli al taglio.
**Evidenza:** in un'animatica il riempimento era a 0,02, contro 0,11-0,74 intorno e 0,32 nella versione precedente. Nel primo fotogramma toccato c'erano 30 px di frangia grigia, contro 1 e 0 nei fotogrammi vicini, mentre le note dicevano «scheggia tolta». I quasi-doppi vicini a un taglio erano già presenti in una versione precedente.
**Quando non vale:** quando il riempimento non viene da una mediana di fotogrammi ma è ricostruito fotogramma per fotogramma, oppure quando il materiale originale non ha grana né movimento, perché in quel caso una toppa ferma non si distingue dall'intorno.
**Cliente/progetto:** generale.

## [2026-11-17] QA lungo su più istanze: prima di giudicare, rileggi HEAD e l'ora della dist, il repo si muove sotto il QA
**Pattern:** in un QA che passa fra istanze, il commit del brief e le catture «new» possono essere superati da una ricostruzione intermedia (correzione di un rilievo). Al primo passo: `git log -3`, data della dist, hash del CSS negli asset della build. Se sono cambiati, misura la differenza (diff delle regole CSS normalizzato, ricattura di 3-4 pagine e confronto pixel con le «new») e scrivi nel verdetto quale commit si carica e che l'elenco md5 del deploy va rifatto. Un rilievo «già noto» del registro va riverificato sulla dist attuale prima di classificarlo.
**Evidenza:** un sito intero: brief su un commit, repo più avanti di un commit (target CSS Safari 14) con dist ricostruita dopo le catture; il rilievo «media query a intervallo» del registro era già corretto. Diff delle regole: solo proprietà brevi espanse; tre pagine ricatturate identiche al pixel.
**Quando non vale:** QA svolto in una sola istanza su un repo fermo, senza ricostruzioni della dist fra brief e catture.
**Cliente/progetto:** generale (un sito, intero).

## [2026-11-17] Immagini ricodificate da un encoder nuovo: il PSNR minimo non indica l'immagine peggiore, guarda le texture fini a 200%
**Pattern:** quando un aggiornamento (sharp, libheif, aom) ricodifica tutti gli AVIF allo stesso `quality`, non scegliere da guardare solo le immagini col PSNR più basso. Per ogni campione affianca main, ramo e sorgente a 100%, 200%, zona liscia e contrasto x4, e scegli anche texture fini e ripetitive (impronte, tessuti, intonaco) e gradienti scuri. Poi confronta le pagine intere fra i due dist e fai la mappa delle differenze: se cadono solo sulle immagini, testo e layout sono provati uguali.
**Evidenza:** aggiornamento di un sito (sharp 0.34.5 a 0.35.5), 15 ritagli. L'immagine col PSNR minimo, una foto di un progetto, a occhio era uguale o migliore di main. L'unico dettaglio perso si vedeva su un'altra immagine (un telefono): una toppa piatta nelle creste dell'impronta a 200%, con PSNR normale. Pagine: home 1440 e 390, differenze sopra 8 solo nelle fasce delle foto, max 47; pagina elenco 0.
**Quando non vale:** grafiche piatte e testo (il logo di un cliente: -3,4 dB e identico a occhio).
**Cliente/progetto:** generale.

## [2026-11-24] Lampi: quando cambia il metro, rimisura anche ciò che è già online; un 16:9 in cover senza tetto peggiora in fretta
**Pattern:** quando cambia il metro di misura, rimisura anche il file che è già online, non solo quello nuovo. Il campo di 10° è una finestra di 341×256 px CSS alla scala massima della pagina. Su un video in `cover` senza tetto quella finestra si stringe a (341/s)×(256/s) px del file, e il risultato peggiora molto più in fretta di quanto suggerisca il «terzo del quadro». Misura per pixel a piena risoluzione, con la finestra che scorre a passo 1 (immagine integrale), e fai scorrere anche la larghezza disegnata, così il rilievo dà già il tetto.
**Evidenza:** caso di uno spot in pagina su un sito: il 16:9 «passa, 22,7%» nel terzo del quadro; nel metro della norma dà 35,7% a 1920 px e 45,2% sopra i 3 lampi al secondo a 3840 (WCAG superata da D ≈ 2811, online da ore). Il 4:5 a 1:1 dà 20,2% per pixel, contro 21,24% a celle da 7,5 px, con uno spread di 0,26 punti su 4 codifiche. Uno script dedicato elabora 1920×1080×480 f in circa 2 minuti. In circa 20 chiamate.
**Quando non vale:** quando il video ha un tetto di larghezza noto a scala ≤ 1, perché lì il terzo del quadro è più severo della norma.
**Seguito (24/11, altri video della stessa pagina):** prima di misurare, leggi nel browser cosa c'è sopra il video: un velo (`::after` con gradiente) cambia l'esito da «supera» a «passa». In un caso: nudo 25,83% WCAG a 2560; sotto il velo 0,74 è 0,80%. Misura sempre nudo e con il velo, e lascia a compliance se il velo conta. Controlla anche la luminanza media del quadro nella finestra peggiore: se resta piatta (in un altro caso 0,49-0,55 con il 100% «sopra i 3/s»), il metro per pixel sta contando grana, non lampi. Uno script dedicato (numero di fotogrammi da ffprobe, viste generiche, velo, dato per fotogramma). In circa 45 chiamate.
**Cliente/progetto:** generale.

## [2026-11-19] Lampi: il controllo automatico scarta i fotogrammi con salita e discesa insieme; rifai il conto per pixel, in loop
**Pattern:** lo script di controllo lampi dà un segno al fotogramma (+1 se sale, -1 se scende, 0 se salgono e scendono entrambi sopra l'area). Così uno stacco che fa salire una zona e scendere un'altra sparisce dal conto. Rifai il conto per pixel su 214x120: sRGB linearizzato, variazioni di 0,10 o più su 1-3 f, il più scuro sotto 0,80, transizioni dello stesso verso entro 3 f fuse, tre giri concatenati per il loop. Per ogni finestra di 24 f conta la quota di quadro con 5 o più e con 7 o più transizioni. Se la quota supera l'11,1%, fai la mappa sopra il fotogramma: le transizioni sui contorni in movimento sono movimento, non lampi; le zone piene sono lampi. Guarda sempre il quadro intero di ogni inserto riusato, anche delle inquadrature «non toccate, identiche al bit alla versione precedente», non solo le zone segnate nel registro.
**Evidenza:** su un'animatica, un fotogramma era dato come «non contato, salita sola». Per pixel era su 68,1% e giù 13,0% nello stesso fotogramma, e non era un lampo solo perché la transizione opposta arrivava 40 f dopo. In due inquadrature c'erano 5 transizioni sull'11-13% del quadro, tutte sui contorni mossi. In circa 30 chiamate. Le inquadrature riusate senza modifiche non le aveva guardate nessuno: in una c'era già dalla versione precedente un frammento scuro con la punta chiara, e il direttore creativo lo aveva perso perché guardava solo le finestre corrette.
**Quando non vale:** video senza stacchi verso il chiaro e senza movimento di camera su luci puntiformi.
**Cliente/progetto:** generale.

## [2026-11-19] Strato audio aggiunto «sotto la musica»: misura se emerge, non solo se c'è, e risali alla fonte delle note sulle licenze
**Pattern:** quando uno strato viene sommato a un mix (v_new = v_old + stem), prova prima il nullo a 24 bit, cioè (new - old) - stem ≤ 1 LSB e 0 fuori dalla finestra. Poi misura l'udibilità: per banda, con inviluppi di 5 ms, il rapporto fra stem e base. Se il livello lo ha deciso il true peak e non il gusto, lo strato è probabilmente coperto. Le frasi sulle licenze in una nota («licenze Splice») vanno confrontate con le docstring e con gli input reali dello script (import, `-i` di ffmpeg). Spesso sono copiate da un altro progetto.
**Evidenza:** colonna sonora di uno spot: esterno a -18 dB, con gli otturatori mai sopra la musica (massimo -2,8 dB) e il brusio sempre almeno 11 dB sotto. Le note di due versioni dicevano «Splice», ma lo script che generava lo strato era sintesi numpy pura (la sua nota: «nessun loop Splice»). Il rischio Splice riguardava un altro spot.
**Quando non vale:** strati che devono restare subliminali per scelta del CD; i rapporti di energia non sono un modello psicoacustico.
**Cliente/progetto:** generale.

## [2026-11-19] Colonna di sintesi: la griglia della cassa e il livello di uno stem riusato si misurano, non si leggono nelle note
**Pattern:** se le note dicono «cassa ogni N f, nessun vuoto», cerca nel codice le regole che saltano gli eventi (qui una funzione che salta la cassa a meno di 3,5 f da un accento). Poi misura con un filtro adattato sulla forma della cassa presa dal codice, con la correlazione normalizzata in ±2 f su ogni punto della griglia. Come controllo negativo usa i controtempi senza cassa. I rivelatori di onset a finestra danno il bordo della finestra: se tutti gli scarti sono uguali (+3,00 f, -1,5 f), è un artefatto. Uno stem riusato da una versione precedente, se prima era sommato dopo il master e ora passa dal gain del master, scende in assoluto: misuralo per proiezione (beta per fotogramma), non dal nome del file. Per le «campane» funziona la prominenza mirata dei parziali noti, 50-600 ms dopo l'evento, con la versione vecchia come controllo positivo. Escludi le armoniche intere del basso (k x f0), che il rivelatore generico confonde con i toni.
**Evidenza:** colonna di uno spot. Mancavano 4 casse su 41 punti della griglia (110, 170, 220, 280) contro il «nessun vuoto» delle note. Correlazione delle casse 0,29-0,59, controllo -0,05. Esterno ×0,493, cioè 6 dB sotto la versione precedente. Porta 3720 Hz da 42,1 a 6,6 dB, campana del titolo 1781 Hz da 56,1 a 2,1 dB. In circa 15 chiamate.
**Quando non vale:** casse diverse lungo il pezzo (il filtro adattato richiede una sola forma); accenti con sub voluti al posto della cassa.
**Cliente/progetto:** generale.

## [2026-11-19] Strati aggiunti a una colonna: rimisura lo strato che doveva emergere, e prova la provenienza di uno stem rigenerandolo
**Pattern:** quando una versione aggiunge strumenti (percussioni, hat, clap) dentro una finestra in cui un altro strato deve sentirsi, rifai il rapporto per banda di quello strato anche se nessuno l'ha toccato. Gli strumenti nuovi riempiono proprio i vuoti in cui emergeva. Per dire «sintesi pura» di uno stem riusato, riesegui lo script che lo genera in una cartella temporanea su copie degli input, poi proietta il file ufficiale su quello rigenerato: se il residuo è circa -98 dB dopo un solo guadagno, la provenienza è provata. Leggere il codice non basta.
**Evidenza:** colonna sonora di uno spot. Con lo strato esterno non toccato, il brusio nella versione precedente superava il resto del mix nel 3,1% del tempo e nella nuova mai (max -2,4 dB); gli otturatori sono scesi dal 10,6% al 4,4%. Stem dell'esterno rigenerato con il suo script di sintesi, guadagno -18,000 dB, residuo -98,3 dB.
**Quando non vale:** script con casualità senza seed o con input che non ci sono più.
**Cliente/progetto:** generale.

## [2026-11-19] Stem riusati da una versione precedente: proietta ciascuno sulle sorgenti, uno può contenerne un altro
**Pattern:** quando una colonna sonora riusa più stem vecchi (es. sound design ed esterno), proietta ogni stem su ogni sorgente nota, non solo su quella con lo stesso nome. Uno stem «sound design» di una versione passata può includere già lo strato esterno, che così nel mix entra due volte: il livello vero è la somma delle proiezioni, non il boost dichiarato. Per una traccia «nuova», un null test dopo un solo guadagno (stem musica contro le versioni vecchie) dice in un numero se c'è forma d'onda in comune. Per un mix con energia quasi tutta sotto 120 Hz, aggiungi un passa-alto a 200 Hz e poi misura la loudness: è la stima dell'ascolto da telefono.
**Evidenza:** colonna sonora di uno spot, nuova versione. L'esterno era x1,072 nel suo stem più x0,210 dentro lo stem di sound design di una versione precedente, per un totale di x1,28, circa +9 dB sulla versione appena prima. Lo strato esterno è alla pari col resto del mix il 50% del tempo, mentre le note dicevano «-21 dB sotto». Null test fra la nuova versione e quella prima 0,0 dB (fra le due versioni precedenti -10,7). Con passa-alto a 200 Hz: nuova versione -24,5 LUFS, versione prima -22,4.
**Quando non vale:** stem passati da compressione o sidechain sul bus dopo la somma (la proiezione lineare non torna).
**Cliente/progetto:** generale.

## [2026-11-21] Atlante pubblico: verifica ogni «ritirato dall'autore» sul registro dei ritiri, e cerca la fonte che contraddice il lato debole
**Pattern:** in un documento che va in pubblico, ogni frase sullo stato di una fonte («ritirato», «non più disponibile») va confrontata con il registro dei ritiri e con la pagina originale. Bisogna dire con esattezza chi ha ritirato cosa, e da dove. Quando l'atlante dichiara di «mettere i fatti a confronto», cerca nelle fonti grezze il fatto che sostiene il lato a cui dà meno spazio. Le citazioni campionate reggevano tutte (20 su 20): l'errore stava nelle attribuzioni globali e nelle omissioni, non nelle citazioni.
**Evidenza:** il documento diceva «ritirato dal suo autore» a proposito di un brief. In realtà un creatore l'aveva ritirato dal proprio repo, e la pagina su Higgsfield era ancora online. Lo stesso errore era stato copiato in un altro playbook. In una sezione il piano sequenza non aveva fonte, mentre un altro brief gira il momento chiave in «one continuous take».
**Quando non vale:** documenti interni non pubblicati, dove lo stato delle fonti non espone a terzi.
**Nota:** dopo una potatura dei playbook, una regola nata da «una prova sola» finisce spesso sotto «Pattern consolidati». Confronta la sezione con il testo della voce.
**Cliente/progetto:** generale.

## [2026-11-22] Master da una bozza approvata: soglia cambiata dal giudice dopo il fallimento, guarda a 1:1 contro l'approvato; i difetti ereditati si segnalano al responsabile dello studio
**Pattern:** quando il CD alza una soglia dopo che la correzione non la passa («meno visibile della bozza approvata»), non giudicare il numero. Monta un foglio a 1:1 sul ritaglio con tre righe, master, bozza approvata e versione precedente, sugli stessi fotogrammi, e allarga di qualche fotogramma oltre la finestra dichiarata. Un difetto presente anche nell'approvato non blocca, ma se a 1080 cambia forma (da blocchi a orlo netto) va segnalato al responsabile dello studio con un fermo immagine. Per «stesso film» bastano: numero di fotogrammi, tagli sugli stessi indici, fotogramma i del master più simile al fotogramma i dell'approvato che a i±1, EN−IT nullo fuori dalle zone dichiarate. Per l'audio: null test dopo cross-correlazione contro l'approvato, beta sullo stem musica (mix − senza musica) per provare le versioni senza musica, e per un tono di sala l'SNR nel suo bin contro lo stem musica. Emerge quando il pad sfuma, non dove il picco è più alto.
**Evidenza:** un film, revisione in italiano. Soglia std ΔL* da 1,0 a 2,18: a 1:1 l'orlo si vede su 10 fotogrammi, uno in più per lato rispetto alla finestra dichiarata di 8. Il tono 1,2-1,8 kHz era «non dimostrato» nella versione precedente: con la musica sta sopra nel suo bin in 72 picchi su 93, fino a 53 dB a 0:18,9. Ricerca di modelli Whisper con un glob ricorsivo nelle cartelle di supporto delle applicazioni: bloccata oltre 10 minuti, usa `mdfind -name ggml-`. In circa 40 chiamate.
**Quando non vale:** master rifatti da sorgenti nuove (non dalla bozza approvata), dove l'allineamento per indice non regge.
**Cliente/progetto:** generale (film per un sito).

## [2026-11-22] Estensione di un fondo per clonazione: la giunta si misura per fasce di colonne, non sulla media della riga; gli assert si rileggono contro la frase del giudice
**Pattern:** quando una toppa allunga un'immagine sotto una riga di giunta, la media per riga (scarto ±3 righe, bande di 8) passa anche se una fascia ha un gradino. Misura invece:
- il salto a 4 righe sulla giunta, per fasce di 20 px;
- per ogni fascia, il p95 dello stesso salto nel master (righe 1900-2040).

Poi guarda a 2× senza guadagno, mettendo la versione precedente sopra e quella nuova sotto. Rileggi gli assert dello script parola per parola contro la soglia scritta dal giudice: chi produce può riscriverla («dalla riga 2056», «≥ master»). Prova anche le bande spostate di una riga: se una banda passa da −1,92 a −2,05, l'eccezione è più larga di quanto è dichiarato. Per una tessera JPEG «risalvata da fuori», togli solo il segmento APP1 XMP e confronta al byte con l'approvata. `xattr -l` dice chi l'ha risalvata (`com.apple.quarantine …;Preview;`).
**Evidenza:** su un'immagine per un cliente, lo scarto globale della riga 2047 vale −0,05 e passa. Sulle colonne 400-420 il gradino vale −2,75, contro un p95 naturale di 2,10: una linea dritta a 2× visibile appena, e netta con guadagno ×3-8. Il registro diceva «il filo non c'è più». Per l'ombra della foglia, lo script verificava la soglia del CD solo dalla 2056 in giù. Su una tessera: tolti 2439 byte di XMP vuoto, il file torna identico al byte all'approvata. Il rilancio dello script in una cartella temporanea (con i file copiati) ha rifatto le 5 uscite con lo stesso md5. In circa 25 chiamate.
**Quando non vale:** giunte su un fondo uniforme senza ombre né bordi che la attraversano: lì la media per riga basta.
**Cliente/progetto:** generale.

## [2026-11-22] Inquadratura sostituita con il suo audio nativo: misura il suono sulla giunta contro il film intero, e il colore sui chiari
**Pattern:** quando un'inquadratura cambia sorgente e porta con sé l'audio nativo, il rischio è un suono già iniziato che entra sul taglio.
- Fai la non regressione esatta sul PCM dell'intermedio (ProRes): dà il primo e l'ultimo campione diverso. Sugli mp4 l'AAC ricodificato dà differenze fino a −19 dBFS di campione, anche se il contenuto è identico.
- Per il suono nuovo, misura nella versione senza musica il picco, la durata a −20 dB, la quota sotto 120 Hz e la classifica fra gli eventi del film intero (banda larga e sotto 300 Hz). Aggiungi il salto dal fondo che lo precede e la loudness momentanea contro il massimo del film. Il confronto con la versione vecchia da solo non dice se diventa il suono più forte.
- Il click si cerca come energia sopra 4 kHz su finestre da 1 ms intorno alla giunta, contro prima, dopo e la versione vecchia.
- Per il colore di un'inquadratura rifatta, misura L\* e b\* anche sui soli pixel chiari (L\*>40): la media sull'intero fotogramma nasconde il cambio che l'occhio vede.

**Evidenza:** un cortometraggio, nuova versione con un'inquadratura sostituita. ProRes identico fino a 2,88752 s e sotto −120 dB dopo 5,564 s; mp4 con musica, dopo 5,7 s, max −19 dBFS. Colpo senza musica: −5,3 dBFS, il transitorio più forte del file, 30 dB sopra i 2,9 s che lo precedono, 92% sotto 120 Hz. Sopra 4 kHz sulla giunta −45 dB, contro −38,5 prima: nessun click. Colore: sull'intero fotogramma L\* +0,6; sui chiari −5,6 L\* e +2,7 b\* contro la versione precedente, mentre il direttore creativo dava solo la media. In 24 chiamate, uno script solo per tutto.
**Quando non vale:** sostituzioni con audio rifatto da zero (foley, effetti), dove la giunta non taglia un suono già iniziato.
**Cliente/progetto:** generale.

## [2026-11-22] Un controllo «nessun pixel chiaro nelle colonne X, righe Y» si rilegge contro l'obiettivo: cerca il soggetto su tutta l'altezza
**Pattern:** quando un taglio è scelto per tenere un dettaglio sottile (baffi, capelli, dita) lontano da un bordo o da una striscia, il controllo del giudice spesso guarda una finestra di righe scelta a occhio. Rifai la misura su tutta l'altezza: la prima colonna con L\* > 22 per ogni riga, e il conteggio dei px chiari sotto la striscia simulata (larghezza in proporzione al mock). Poi calcola l'x0 massimo che rispetta l'obiettivo scritto, così il rilievo dice già la correzione. È la seconda volta nello stesso giorno (vedi la voce analoga dello stesso giorno): un assert verde dice solo che la finestra scelta è pulita, non che la frase del registro è vera. Candidato da promuovere in cima alla prossima potatura.
**Evidenza:** un felino per la grafica di un negozio online chiuso. Il controllo sulle righe 460-760: prima colonna chiara 243, un punto isolato. Su tutta l'altezza la punta del baffo è alla colonna 178 (righe 1136-1137), 18 px dal bordo del fronte; 44 px chiari sotto una striscia di 6/218. Registro e CD dicevano «baffi interi anche con la striscia». In circa 45 chiamate, compreso il rilancio di tutta la catena in una cartella temporanea.
**Quando non vale:** soggetti compatti con bordo netto (un oggetto, un volto intero), dove la bbox del soggetto basta.
**Nota (2026-11-22 sera):** al giro dopo, la prima colonna chiara per fasce di 150 righe e la punta convertita in mm dicono in una riga fino a quale striscia regge il taglio (88 px = 13,6 mm). Se compliance chiede a QA di scrivere nel registro, la riga va chiesta al lead.
**Cliente/progetto:** generale.

## [2026-11-22] Pagina di prova a tempo: premi due volte su ogni passo senza timer, e misura a DPR 1,25 e 1,5
**Pattern:** una pagina che alterna passi a tempo e passi a comando si rompe sul doppio tocco, non sui tempi. Nel browser vero, con Playwright, misura i tempi con rAF via addInitScript. Poi prova, passo per passo: doppio spazio, doppio clic, tasto tenuto, clic durante il timer, ricarica, e 120 ricariche per il mescolamento. Se `avanti()` fa `passo++` senza un blocco di qualche centinaio di ms, il doppio tocco su un passo libero salta il passo dopo. Con `image-rendering: pixelated`, la resa fedele si ha solo a DPR 1 e 2: a 1,25 e 1,5 le colonne escono di 1 e 2 px alternati. Controlla anche che le istruzioni dicano cosa fare con le parole delle tessere civetta.
**Evidenza:** pagina di prova di un test di lettura. Timer a 2999,9-3001,2 ms, rete solo locale, DPR 2 identico al file. Il doppio spazio sul secondo passo porta al quarto (tessere nitide) e salta un passo intermedio. A DPR 1,5: 116 colonne singole e 112 doppie. In circa 40 chiamate.
**Quando non vale:** pagine a un solo passo o a soli timer, senza input dell'utente.
**Cliente/progetto:** generale.

## [2026-11-22] Foglio di confronto per il cliente: ogni riquadro contro tutte le sorgenti candidate, poi i cm alla scala «adatta alla finestra»
**Pattern:** per provare «A è A, B è B, al posto giusto», ritaglia ogni riquadro alle coordinate della specifica e confrontalo con la riduzione Lanczos di **tutte** le sorgenti candidate (anche quelle da 267 contro quelle da 800): 0,000 sulla giusta e > 0 sulle altre prova insieme sorgente, posizione, misura e scambi, in uno script. Poi prova A/B senza i nomi dei file: spostamento misurato fra le sorgenti e fascia misurata sul foglio, con il verso atteso. Infine converti in cm ciò che il giudizio chiede di vedere (titolo, fronte) alla scala con cui il cliente apre il foglio (adattato alla finestra, circa 50 punti per cm su un retina): sotto i 3 cm un «titolo grande» va detto al lead di farlo ingrandire. Cerca anche i riquadri a scala diversa accanto agli altri (un dettaglio ingrandito alto quanto i pezzi interi si legge come proporzione vera).
**Evidenza:** fogli di confronto per un libro, 13 riquadri: 13 a 0,000; A contro B 13,4 sui fronti, 6,4 sui ritagli; fascia titolo-orecchie A 27 px, B 44 (attesa +17,6). Fronti adattati su un 13": circa 4,4 cm, il titolo circa 2,2 cm. Lato a 3,2 volte la scala dei fronti, alto come loro: sembra un libro spesso 12% della larghezza invece del 3,7%. In circa 15 chiamate.
**Quando non vale:** fogli composti da una pipeline di cui si rilancia lo script con md5 identico (lì basta l'md5); riquadri ritoccati dopo la riduzione.
**Cliente/progetto:** generale.

## [2026-11-23] Parola tagliata dal rifilo: i bordi si misurano sulla faccia rifilata, non sul sangue; le maiuscole sulle aste, non sull'estensione
**Pattern:** quando un titolo «poggia sul sangue e il rifilo lo taglia», chi produce misura i bordi sul file col sangue. Ma la gamba di una R (o di una K o di una X) tocca il suo massimo proprio nei mm che si tagliano. Rimisura i bordi per tre fasce: sangue intero, faccia rifilata, solo i mm tagliati. Poi rifai il confronto sulle celle del foglio che vede il cliente. Per un'altezza delle maiuscole «letta sul PNG», somma la copertura ((fondo − R)/(fondo − inchiostro)) lungo le aste dritte. Il conteggio dei pixel con R<130 su tutta la riga misura l'estensione, che comprende anche la sporgenza delle lettere tonde. È la terza voce in due giorni che dice la stessa cosa: il numero del rapporto è giusto per la finestra che ha scelto chi produce, e il giudice lo trasferisce alla vista del cliente.
**Evidenza:** un libro, parola del titolo che finisce in R. Sul sangue x 17,01-197,91, sulla faccia rifilata 17,01-195,79, contro il riferimento a 197,74: −1,95 mm (soglia 0,5), −4 px sul foglio a 440, −3 px nelle tessere a 534 (soglia 2). Il direttore creativo aveva scritto «già noto: 198,0 contro 197,82». Riga in maiuscole del fronte: 22 px (1,86 mm) con R<130 in 11 righe tonde, 21,44 px (1,81 mm) sulle 114 righe d'asta, contro la soglia di compliance di 1,85 sul PNG. In circa 45 chiamate, senza scipy (labeling a mano, cv2 disponibile nel venv).
**Quando non vale:** parole che finiscono con un tondo o un'asta verticale (una S finale: bordo a metà altezza), e titoli che non toccano il rifilo.
**Cliente/progetto:** generale (libri).

## [2026-11-23] «Si vede l'ingrandimento a schermo?»: prima calcola la densità effettiva, poi guarda a 1:1; e l'ora del registro si prende da `date`
**Pattern:** per una foto ingrandita k× nel file di stampa e mostrata in pagina, calcola quanta densità della sorgente arriva a schermo: k × (px del derivato / px del file) × (px fisici della cornice / px del derivato). Sotto 1 la pagina riduce, e di solito la trama non si vede. Guarda comunque i ritagli 1:1 delle catture native (dita, unghie, bordi), e a 200% per sapere quanto margine resta. Se chi produce misura sul rect un criterio «primo schermo», fai catture vere senza forzare `eager` e leggi le bande d'inchiostro sui pixel nella cornice: in una chiamata il numero di chi produce si conferma o cade. Le righe di registro riportano l'ora di `date` letta in quella chiamata, mai un'ora stimata.
**Evidenza:** una pagina di un sito, seconda correzione. Il fronte a 1,82× arriva a 0,64 (1440 DPR 2) e a 0,77 (390 DPR 3): a 1:1 nessuna trama, a 200% una pelle un po' morbida. Il rect di chi produce era uguale al centesimo; sui pixel il rosso vuoto massimo è 44,5 CSS. Nel registro avevo scritto 18:04-18:24, ma il QA è durato 18:00-18:07: corretto prima di consegnare. In circa 25 chiamate.
**Quando non vale:** foto mostrate sopra la densità della sorgente (zoom, lightbox, schermi 4K a tutta larghezza): lì si guarda solo a 1:1.
**Cliente/progetto:** generale (uno store chiuso).

## [2026-11-23] Soglie di lunghezza fissate sui numeri di chi produce: prima rifai la sua unità, poi l'arco vero
**Pattern:** quando il giudice scrive una soglia in mm su una misura di chi produce (per esempio «tratto più lungo sotto 3: R ≤ 6»), leggi lo script che l'ha generata prima di misurare. Un contorno di `cv2.findContours` con CHAIN_APPROX_NONE ha passi diagonali. Se la lunghezza è «numero di punti / px per mm», la diagonale vale 1 invece di 1,414 e il tratto esce più corto del vero, fino al 29% su un tratto obliquo. Misura nei due modi: con il conteggio di chi produce, per riprodurre il suo numero, e con la somma dei passi, l'arco vero. Se le due misure stanno ai lati della soglia, non bocciare e non approvare in silenzio. Scrivi che la differenza sta nel righello, non nell'immagine, e lascia al giudice la scelta dell'unità. Prima, guarda a 1:1 dove cade ogni tratto (per esempio su un petalo o sul fondo).
**Evidenza:** su un libro illustrato, nell'unità dell'AD: R 5,50 (AD 5,42) e G 12,18 (AD 12,01). In arco vero: R 6,03 e G 13,76, contro soglie di 6 e 13. Su un altro soggetto, R: 40,36 contro 46,88. Tutti i 20 tratti stanno su un petalo. In circa 30 chiamate.
**Quando non vale:** soglie definite dal giudice con un metodo scritto (unità e passo), o tratti tutti orizzontali e verticali.
**Cliente/progetto:** generale (uno store chiuso, libri).

## [2026-11-24] «Sfasamento 0 campioni» è audio contro audio: il sincrono con l'immagine si misura sul fotogramma del contatto
**Pattern:** se un'inquadratura cambia sorgente e l'audio resta quello della prova, il report dice «sincrono provato» perché l'audio coincide al campione. Non dice dove cade il suono rispetto all'immagine. Converti il tempo del suono in fotogramma (t × fps), poi guarda una striscia 1:1 dell'oggetto da 3 f prima a 3 f dopo: il contatto è il primo fotogramma senza luce fra le due superfici. Per sapere se lo sfasamento c'era già nell'approvato: fotogramma più simile della prova = stesso indice in quella finestra.
**Evidenza:** in un cortometraggio, il clack cadeva a f390,8 e la cornetta toccava le forcelle a f392-393, quindi il suono arrivava circa 2 f in anticipo. Lo sfasamento c'era già nella prova approvata, ma il report e il direttore creativo scrivevano «clack sul contatto». È successo in 2 chiamate.
**Quando non vale:** suoni senza un evento visibile (fuori campo, ambiente).
**Cliente/progetto:** generale (un film per un sito).

## [2026-11-24] Scritte fotogramma per fotogramma: OCR Vision a tasselli, sempre con un controllo positivo
**Pattern:** `VNRecognizeTextRequest` sul quadro intero a 1080 non legge testo di 10-11 px (0 su 1 nel controllo). Con `regionOfInterest` su 4×3 tasselli sovrapposti lo legge (2 su 2). Fai così: compila con `swiftc -O`, decodifica tutti i fotogrammi in PNG con la regola bt709, e prima inserisci un testo piccolo in un fotogramma di controllo. I falsi positivi sono segni come «-», «=» o numeri sulle lampade sfocate: guarda ogni risultato a 2×. Copre ogni fotogramma, dove l'occhio vede solo i campioni.
**Evidenza:** 948 fotogrammi (EN e IT) in circa 1 minuto per lingua: 15 segni non alfanumerici sulle lampade e un «114» al fotogramma 225, falso. Script Swift dedicato, scritto per il controllo.
**Quando non vale:** testo stilizzato, in prospettiva forte o molto sfocato (Vision non lo legge: lì servono i fogli a 2×); marchi senza lettere (loghi grafici).
**Cliente/progetto:** generale.

## [2026-11-24] Persona tolta con AI: cerca il suo contorno nel nuovo, e verifica anche la parte vecchia che una frase usa come paragone
**Pattern:** primo, metti affiancati il vecchio e il nuovo, a 3×, su ogni punto dove la persona toccava l'oggetto che resta (mano sul colletto, dita sulla gruccia). Il bordo della maschera lascia un filo e un salto di tono che ricalcano esattamente il contorno della parte tolta. Secondo, una frase per il cliente del tipo «il nuovo X finisce come il vecchio Y» va controllata anche su Y, che nessuno guarda perché «c'era già». Terzo, con un tetto di immagini, unisci in un solo file le viste che mancano (la fila dei fronti con volto e abito vecchio/nuovo) e leggi l'ordine reale nello script, non nel nome del file.
**Evidenza:** su una grafica per un capo, la «linea sottile scura» del colletto, segnalata dal direttore creativo come un difetto qualsiasi, era il bordo del pugno tolto, più un salto da bianco caldo a bianco verdino: 7-8 mm sulla faccia stampata. Il polsino destro descritto «sopra» una lettera della scritta in realtà scendeva accanto alla lettera fino alla traversa. Nella vista unita della fila, due grafiche risultavano in ordine invertito rispetto a quanto indicava il nome del file. 7 immagini, rapporto scritto dopo ognuna.
**Quando non vale:** oggetti tolti che non toccavano niente di ciò che resta; frasi che non fanno paragoni.
**Cliente/progetto:** generale.

## [2026-11-24] Linea tolta per clonazione con assert su una soglia di tinta: misura il filo contro il colletto di controllo, e il salto al bordo della maschera
**Pattern:** un assert «0 px con R−B > 12» prova che il nucleo scuro è sparito, non che la traccia lo sia. Misura tre cose: (1) profilo per colonna della tinta (R−B medio) sulle righe della linea, contro una zona di controllo della stessa materia, e componenti connesse con la soglia al massimo del controllo, non a quella dell'assert; (2) il salto di tinta e di luma fra 5 px a sinistra e 5 px a destra del bordo della maschera, riga per riga: se resta, la sagoma dell'oggetto tolto si legge ancora anche senza linea; (3) con un accordo di tono limitato a una zona, il gradino nuovo sul bordo della zona. Poi base a 3× con una riga a saturazione ×6, e fronte a 3×, 1:1, 0,5×. Una frase per il cliente «non resta niente» si giudica su queste viste, non sugli assert.
**Evidenza:** su due varianti a confronto di una foto prodotto: assert tutti verdi, bruni 98 → 0, ma filo rosato R−B +4,4/+5,4 su 2 colonne contro −1,8 del controllo (componente di 48 px), leggibile a 1:1; in una delle due il salto al bordo della maschera restava −7…−9 R−B e disegnava la nocca. Tutte e due respinte. 4 immagini, circa 20 chiamate.
**Quando non vale:** linee tolte su un fondo con trama forte, dove la tinta di controllo varia più del filo.
**Cliente/progetto:** generale (nato su un lavoro per un negozio online).

## [2026-11-24] Stringhe vietate in un PNG: cerca nei chunk di testo, non nei byte interi; celle diverse fra due metodi: rifai il metodo dell'altro prima di spiegare
**Pattern:** primo, separa i chunk (con CRC verificato) e cerca nomi di clienti e note interne solo fuori dagli IDAT. Controlla anche che non ci siano byte dopo IEND. Una sigla di 3 lettere compare per caso nei pixel compressi circa (byte dell'IDAT)/16,7 milioni di volte, quindi un «True» sul file intero non vuol dire niente. Scrivi «assente nel testo, N volte per caso negli IDAT». Secondo, quando le celle minime del giudice e le tue divergono di oltre 0,05, rifai il suo metodo con i tuoi array finché escono i suoi numeri al centesimo. I parametri da provare sono la forma dell'anello, il lato della cella intero o con decimali, la soglia di pixel e la posizione come angolo o come media. Poi spiega lo scarto con il parametro che lo causa. La fase della griglia da sola sposta la minima fino a 0,5.
**Evidenza:** verifica di un'immagine per un progetto editoriale. La prima istanza aveva scritto «nomi dei clienti: True»: era una sigla di 3 lettere negli IDAT (12,4 MB, attese 0,74 occorrenze). Le celle del giudice usavano 35,456 px e anello quadrato, quelle ufficiali 35 px e disco: E 3,62 contro 4,125, R 3,27 contro 3,124. Riprodotte al centesimo; la soglia di 60 o 100 px non cambiava nulla. In circa 30 chiamate, 0 immagini aperte.
**Quando non vale:** formati con metadati non compressi dentro il flusso (JPEG con XMP, TIFF): lì si cerca nei segmenti APP e nei tag.
**Cliente/progetto:** generale (store chiuso, libri).

### Video in pagina contro il master: togli la deriva di colore prima di applicare una soglia assoluta; per i lampi guarda dove cadono, non solo quanti sono
**Pattern:**
- **Deriva di colore.** La cattura di un `<video>` nel browser non è il master decodificato. In Chrome e WebKit lo schermo vale circa 1,05×master + 4/5 per canale, quindi +9 in media. Il file web decodificato con ffmpeg invece differisce dal master di circa 1.
  - Per questo una soglia assoluta come «pixel ≤6/255 contro il master» fallisce ovunque, anche dove sopra il film non c'è niente.
  - Si misura rispetto a una zona di controllo dello stesso fotogramma, che non è mai coperta. In alternativa si stima la retta schermo = a·master + b e si confronta dopo averla tolta.
  - Un residuo vero, come un velo, dà da 50 a 150; la deriva da 7 a 15.
- **Lampi.**
  - Dopo la quota sullo schermo intero, mappa per pixel la finestra peggiore sopra un fotogramma.
  - Poi calcola la quota dentro un campo di 10°, cioè un riquadro di 1/3×1/3 dello schermo. Se lì resta sotto il 25%, passa anche quando supera il 2,77% dello schermo intero.
  - La mappa dice anche cosa sfarfalla: l'ipotesi a occhio («le carte che cadono») era sbagliata, erano le plafoniere.
**Evidenza:** QA di una pagina con video, 24/11.
- In una scena: 5 casi per motore fra 7 e 15 contro il master, tutti spiegati dalla deriva. Il builder dichiarava 2316/2316: probabilmente contro un riferimento passato dallo stesso percorso di colore del browser, non verificato.
- In un'altra inquadratura: 3,68% dello schermo con ≥5 transizioni/s, 22,7% nel campo di 10° peggiore. Le componenti sono 17, la più grande copre l'1,3%. La luminanza media resta piatta a 0,05.
**Quando non vale:** confronto fra due catture dello stesso browser, quindi stessa pipeline di colore: lì le soglie assolute reggono.
**Nota di lavoro:** in zsh `rm *.raw` senza file corrispondenti annulla l'intero comando (nomatch). Usa `setopt nullglob` o `find -delete`.
**Cliente/progetto:** generale (sito, video in pagina).

## [2026-11-24] Clonazione rifatta dopo un filo: misura anche a* (verde), poi decidi sull'occhio; un'eccedenza sulla grana non è ancora un difetto visibile
**Pattern:** i criteri sulla tinta di chi produce misurano di solito un asse solo (R−B). Rifai filo contro vicini in Lab, per bande di 6 righe, contro terne di colonne di un controllo pulito (centro − media dei lati, p95). Una valle sotto tutti e due i vicini è il segnale; dove un vicino è una piega calda il filo sta «fra i due» e non è una valle. Poi giudica su fronte 3× nudo e ×6, 1:1, 0,5×, più l'alto-passo ×4 per la toppa ripetuta (NCC di patch 11×11: un solo gemello = la sorgente) e il profilo |Δluma| di riga per le cuciture. Il verdetto viene dalle viste; i numeri fuori grana ma invisibili vanno in nota, con la coordinata, per l'occhio del cliente.
**Evidenza:** su un'immagine di uno shooting prodotto, i cinque criteri di chi produce erano verdi (R−B); valle di a* 1,4-1,6 (ΔE ≈ 2) alle righe 1002-1014 contro Δa* p95 0,5 del controllo, invisibile a 3× nudo e a 1:1 su bianco con grana. Approvata alla revisione finale; giunzioni 2,3-4,9 contro 2,8-6,1 fuori. 5 immagini, circa 15 chiamate.
**Quando non vale:** fondi lisci senza grana, dove ΔE 2 su una striscia lunga si vede; stampa, che non si giudica da schermo.
**Cliente/progetto:** generale (nato su un lavoro per uno store online).

## [2026-11-24] Ritaglio verticale di un film: i lampi si concentrano. Misura il film intero e prova x0 a gradini. Per «EN e IT divergono prima del taglio» guarda l'intermedio senza perdita.
**Pattern:**
- **Lampi.** Un ritaglio più stretto non toglie lampi. Al contrario, concentra le sorgenti che sfarfallano (plafoniere) in un campo di 1/3 × 1/3 più piccolo, e la quota del campo sale anche se sullo schermo scende.
  - Misura il file 4:5 sul film intero, in loop, con tutte le finestre di 1 s, e trova il peggiore. Spesso è un'altra inquadratura rispetto al 16:9.
  - Poi fai scorrere x0 a passi di 10 px, con la finestra vera di ogni inquadratura e in loop, così il rilievo dà già la correzione e il margine. Rifallo con celle 2 volte più fini: vicino alla soglia il campionamento sposta il valore di 1-3 punti.
  - Un x0 che la tabella dello sweep dà come «passa» va confermato sul file ricodificato.
  - Vicino alla soglia, riporta lo spread fra almeno quattro campionamenti e scrivi quale riproduce il metodo che fa testo.
  - Dichiara quale lettura del «campo di 10°» applichi (quadro del file, riquadro WCAG 341×256, schermo del dispositivo). Danno numeri diversi, e la scelta spetta al CD.
- **EN e IT diversi prima del taglio di lingua.** Confronta i framemd5 degli intermedi senza perdita del montaggio (ProRes). Se sono identici, la differenza nell'H.264 viene dalla lookahead e da mbtree prima dell'I del taglio (qui 14 f), non dal contenuto.
- **SSIM.** Il filtro `ssim` di ffmpeg (8×8, con la crominanza) e la gaussiana 11/1,5 sulla luma differiscono di 0,01-0,02: scrivi quale metodo usi prima di confrontare.
**Evidenza:** un film, versione 4:5 dell'apertura. Inquadratura peggiore: 22,71% nel 16:9, 25,78% nel 4:5 a x0 758 (26,0-28,2% con celle più fini). A x0 835 vale 18,4%, e il peggiore del film passa a un'altra inquadratura (23,3%). I ProRes EN e IT sono identici fino al fotogramma 286, mentre gli H.264 divergono dal fotogramma 273 (|ΔY| medio 0,3-0,6). Griglia nei neri del 4:5: 1,60 contro 1,08 del 16:9, visibile solo a guadagno. In circa 22 chiamate.
Smentita parziale, stesso giorno: il primo sweep di x0 sul master ritagliava anche l'inquadratura precedente allo stesso x0, mentre nel file quell'inquadratura ha la sua finestra. Le finestre di 1 s a cavallo della giunta erano quindi sbagliate: a 758 davano 28,16% invece di 25,45%. Un x0 dato come «passa» dalla tabella (770 → 24,84%) sul file ricodificato a 772 ha dato 25,39%.
**Quando non vale:** ritagli che non stringono il quadro (letterbox), o film senza sorgenti che sfarfallano.
**Cliente/progetto:** generale (un sito, video in pagina).

## [2026-11-24] Un «alone» accanto a una zona clonata: confrontalo col master prima di accettare la lettura di chi ha prodotto; con un margine di contrasto sotto 0,05, dichiara la fase della griglia
**Pattern:**
- **Alone vicino a una clonazione.** Prima di accettare una lettura come «riflesso», fai la differenza master − sorgente pulita intorno al punto. Poi mostra in una vista sola master | pulita | contorno della maschera, ingrandita 4×. Se nel master lì c'era un oggetto (una spia, un'etichetta) e la luma del punto è ancora 5-15 volte quella del fondo, è un residuo fuori maschera. Si tratta di una nuova clonazione, quindi ripassa dal controllo compliance, anche se il colophon non cambia.
- **Margine piccolo sul contrasto a celle.** Il metodo ufficiale del contrasto a celle deve avere una copia versionata, non solo uno script temporaneo. Prima di usarlo, rifai un controllo positivo su un fronte già approvato (numeri al millesimo). Se il minimo è entro 0,05 da 3,0, fai scorrere l'origine della griglia di 0-30 px a passi di 5 (49 fasi) e scrivi quante fasi scendono sotto la soglia. Il verdetto resta quello del metodo ufficiale, ma chi sceglie deve sapere che ogni ritocco sotto il titolo lo rimette in gioco.
- **Prova della catena dichiarata.** Ricostruisci la catena dalla sorgente senza importare il codice di chi ha prodotto. La coda del colophon è provata sui pixel se la ricostruzione dà 0 px diversi fuori dal titolo e se, togliendo un passo (gamma, velo), dà milioni di px diversi.
**Evidenza:** un progetto editoriale, 24/11. Il direttore creativo aveva letto come «riflesso dell'oblò» un punto di 3×4 mm sulla spalla sinistra. Era invece la coda di una spia presente in un'altra scena: luma 0,013-0,023 contro 0,0015 del pannello, 0,17-0,20 nel master. Su un fronte il contrasto era E 3,036 col metodo ufficiale, da 2,964 a 3,101 sulle 49 fasi (1 sotto 3,0). Su un altro fronte era ≥ 3,302 in tutte le fasi. Catena ricostruita: 0 px diversi fuori dal titolo; senza gamma 7,6 milioni, senza velo 1,67 milioni.
**Quando non vale:** clonazioni su fondi con grana forte, dove un residuo di pochi px non si separa dal rumore (lì decide la vista a 1:1). E margini sopra 0,1, dove la fase non sposta il verdetto.
**Cliente/progetto:** generale.

## [2026-11-24] Leggibilità di un titolo sulle riduzioni (tessere, fila, foglio): il metodo a celle non scala. Confronta col libro approvato, misurato nello stesso modo.
**Pattern:**
- **Il metodo a celle vale solo sulla faccia piena.** Per le riduzioni:
  - porta l'alfa del titolo in INTER_AREA alla scala s;
  - nucleo con alfa > 0,5;
  - anello di round(1 mm·s)+2 px;
  - celle di round(3 mm·s);
  - CR = (L nucleo+0,05)/(L cella+0,05).
- **Aggiungi 1 px di guardia fuori dall'alfa > 0,02.** Il ricampionamento Lanczos lascia un alone chiaro fuori dall'alfa ridotta. Senza guardia una cella può cadere sull'alone: è successo a 534 px, che dava 1,78 invece di 2,98.
- **Come dichiarare il risultato.**
  - Il numero assoluto non è robusto, perché varia di 0,1-1,1 con la sola guardia.
  - Il verdetto viene dal confronto con il libro approvato misurato allo stesso modo, a ogni scala.
  - Dichiaralo come metodo adattato, mai come «ufficiale».
- **Prova di forma senza importare il codice di chi ha prodotto.**
  - Riscrivi la funzione.
  - Fai il controllo positivo sul libro approvato: deve dare 0 px.
  - Fai il MAE contro tutti i fronti candidati, vecchi compresi: 0 solo sul fronte giusto.
  - Questo prova «ridotti e basta» meglio di qualunque assert.
- **Brief che vieta la cartella temporanea di sistema.** Per il cancello il progetto non è scrivibile, quindi il brief non si può rispettare. Dillo nella prima riga del rapporto e nel ritorno, e lascia la copia al lead.
- **Ore del registro (ricaduta della voce del 23/11).** Prendile da `date` a ogni riga, mai stimate. Qui le ho stimate e sono finite 4-15 minuti avanti, poi corrette in chiusura con le date dei file.
**Evidenza:** facce di un titolo, 24/11. Due tessere ricostruite: 0 px contro l'approvato e contro il libro di riferimento. Con la guardia, la prima tessera 3,44 / 2,98 / 2,90 / 2,83 / 3,16 (800/534/267/fila/foglio) contro il libro approvato 3,33 / 2,66 / 2,44 / 2,40 / 2,97. Controllo positivo sulla faccia piena: 3,036. In circa 25 chiamate, con 3 viste per 1,57 MB.
**Quando non vale:** titoli che nelle riduzioni scendono sotto i 3 px di asta, dove nessuna cella sta nell'anello. Lì decide la vista a 1:1.
**Cliente/progetto:** generale (nato sulle tessere di uno store online).

## [2026-11-24] Lampi, lettura C: separa il movimento dal lampo d'area prima di dare un numero; la tolleranza di sincronia decide l'esito
**Pattern:**
- Quando A (pixel con ≥ N transizioni nel secondo) non passa, misura C con la catena alterna max-min sull'area della finestra, con uno script dedicato e un test sintetico. Tre controlli per sapere cosa conta il metro:
  - `transitions()` sulla **media del quadro intero**, che dà i lampi d'area interi;
  - la quota dei pixel comuni a **tutte** le transizioni della catena;
  - grana contro luce: l'ampiezza mediana, le zone 8-connesse, la prova della media 8×8 px.
- Riporta sempre 4 tolleranze (t0, ±1 libera, ±1 senza doppio conteggio, ±1 con lampi a ≥ 3 f) e lascia la scelta a compliance: a ridosso della soglia è lei a cambiare l'esito.
- Misura anche ciò che il brief tratta come «rumore»: lì può esserci il lampo vero.
**Evidenza:** 24/11, risultati:
- uno spot a 1920: A 31,94%, C 6,1% (t0) e 15,8% (±1). È una figura sfocata in movimento, con lo 0,5% di pixel comuni. Il flash in scena fa 2 transizioni d'area nel secondo.
- un altro video a 3840: C 9,7 / 28,0 / 26,8 / 15,3 secondo la tolleranza.
- un clip dato come «grana»: tessuto in macro in un primo tratto, ma più avanti stacchi chiaro-scuro su tutto il quadro (6 transizioni della media in 25 f) e C sopra anche a t0 (33,1%, il 21,9% di pixel comuni).
- un clip con vegetazione in macro: t0 16,7% e ±1 46%.
**Quando non vale:** quando c'è un solo lampo d'area evidente: lì basta il conteggio dei lampi interi.
**Cliente/progetto:** generale (nato su un sito).

## [2026-11-24] Scheda e metadati «veri per la faccia»: ogni operazione dichiarata si prova con un diff della sua derivata *dentro la finestra*; il «letto dal PNG» di chi produce va rifatto con un OCR che non conosce il testo
**Pattern:**
- **Sezione delle operazioni e `Comment`.** Per ogni operazione dichiarata, metti a confronto il file prima e dopo quell'operazione, con le coordinate della finestra della faccia:
  - clonazione: il file ritoccato contro il master, isole con `connectedComponents`;
  - correzione locale: grezzo contro la passata di ritocco successiva.
  - Conta i px cambiati dentro la finestra. Se sono 0, l'operazione non sta su quella faccia e la riga va tolta (salvo la regola «la scheda descrive il libro», che vale solo per la scheda e non per il `Comment`).
- **Catena del ritaglio.** Rifalla con la tua LUT e lo stesso ricampionatore: deve dare 0 px. Poi tre controlli negativi: senza gamma, finestra +6 px in x, finestra +6 px in y. Tutti e tre devono dare una differenza media di molte unità. Un «indipendente» che usa lo stesso Lanczos di PIL dà 0,0000 per costruzione: non conta come prova.
- **Testo «letto dal PNG».** Se chi produce fa template matching alle posizioni note su candidati presi dai testi attesi, il controllo prova soltanto che il testo atteso c'è. Va rifatto con OCR Vision su un ritaglio della scheda, con controllo positivo su una scheda approvata (script OCR che ordina per riga).
- **Funzione di chi produce, quando importarla sporca il progetto** (crea cartelle di lavoro, `.pyc`). Estraila con `ast` dal file e fanne `exec` in un namespace con le sole costanti. Così rifai la tessera su base dx e base sx e vedi quale dà 0 px.
- **Prefisso md5 negli assert** (8 caratteri): rileggi l'md5 intero e segnalalo come rilievo di metodo.
**Evidenza:** retro di due facce di un libro, 24/11:
- clonazione: 6.470 px nella finestra, tutti in un'unica isola;
- correzione locale su una faccia: 420.643 su 423.065 px nella finestra;
- negativi della catena: 8,8 / 15,8 senza gamma, 9,8-11,2 con lo spostamento;
- OCR: tutti i titoli letti al carattere, una faccia con la sezione delle operazioni a due righe;
- tessera originale via AST: 0 px su dx, 70.787 su sx.

In circa 20 chiamate.
**Quando non vale:** facce senza finestra, cioè fronti a tutta pagina. Lì si confronta la faccia intera.
**Cliente/progetto:** generale.

## [2026-11-24] «È cambiata solo X»: la prova è una traslazione pura con k esatto, e il margine delle derivate scalate è quello della funzione più il supporto del filtro
**Pattern:**
- **Cambio dichiarato come spostamento** (per esempio l'interlinea). Prendi la bbox del diff, poi verifica tre cose:
  - nuovo[r+k] == vecchio[r] sulla fascia, a 0 px;
  - k±1 non dà 0 px (controllo negativo);
  - le righe lasciate libere sono tutte del colore di fondo (nessun residuo).
- **Confronto su derivate scalate** (tessere 534/267 fatte con Lanczos dalla 800). Il margine attorno alla zona protetta è ceil(margine della funzione × s) + 3 (supporto del Lanczos). Un «residuo» di decine di px a 267 di solito viene da un riquadro senza il margine della funzione, non da un difetto: prova le convenzioni di arrotondamento (int, round, floor/ceil) prima di aprire un rilievo.
- **Prima di chiudere, rileggi la cartella.** Il giudizio del CD può arrivare durante il QA e cambiare la decisione su cosa passa al titolare dello studio.

**Evidenza:** retro di un prodotto, 24/11:
- k=63: 0 px; k=62 e k=64: 2.651 px;
- il rilievo «25 px» dell'AD riprodotto con margine 0, m=3; 0 px con margine 4 px × s più 3;
- giudizio del CD arrivato alle 15:30 (bocciatura della versione in esame) letto prima della chiusura del QA.

**Quando non vale:** cambi che toccano anche il glifo o il colore. Lì la traslazione non dà mai 0 px e si torna al diff zona per zona.
**Nota (2026-11-24, prezzo 30→80), cambio di un glifo:**
- **Prova che il glifo nuovo è del font.** Rifai la riga con codice tuo e i parametri dichiarati: deve dare 0 px sul vecchio e 0 px sul nuovo.
- **Prova del peso e del passo.** Confronta l'area e il passo della cifra nuova con quelli della vecchia, sempre contro il font misurato a 20×. La sovrastima del raster è uguale per le due cifre (+3%), quindi wght ±100 si vede (1,02 / 1,12 / 1,22).
- **Controlli negativi.** ±1 px, wght, corpo. Mezzo pixel dà 0 px, perché PIL aggancia l'origine all'intero.
- **Chunk anche sui derivati.** Controlla i chunk anche su tessere, fogli e fila, non solo sul file principale. Qui le tessere di un prodotto avevano preso un `pHYs` che l'approvata non aveva, e il controllo di chi produceva copriva solo i retro.
- **Cerca il valore vecchio anche nei pixel.** Guarda le immagini delle pagine (la foto del retro di un prodotto diceva ancora «30 €»), non solo il testo, e cerca nei file di copy più recenti di quello citato dalla nota.
- **Ore dei pezzi.** Mi è ricapitato di scrivere un'ora di fine stimata: l'intestazione del pezzo si scrive dopo il `date`, non prima.

**Nota (2026-11-24, pagina prodotto a 80 €), pagina intera prima/nuovo nel browser:**
- Fai **due catture per versione**. Due contesti Chrome sulla stessa pagina hanno dato 782 px di rumore sparso; prima contro nuovo ne dava 491 nelle zone attese più quei 782. Con le coppie prima/prima2 e nuovo/nuovo2 il rumore si isola, e prima contro nuovo scende a 0 px sparsi.
- Il «prezzo vecchio nei pixel» si cerca con l'OCR su **tutte** le immagini dello store. Poi si separa per prodotto: c'erano 22 «30 €», tutti di un altro prodotto (una rivista), che restava a 30. Senza separarli sarebbe stato un falso rilievo.
- La pagina va provata con lo script, lanciando una copia in una cartella temporanea con la sola radice cambiata. Il vecchio deve dare l'md5 di prima e il nuovo quello di oggi.

**Cliente/progetto:** generale.

## [2026-11-24] Mappa t → nativo di un montato: due metodi, una media sintetica come controllo positivo, e il profilo dove la sorgente è ferma; uno «scatto» si misura sotto la fascia che cambia
**Pattern:**
- **Mappa.** Usa la struttura (gradiente ridotto) e la grana (luma meno gauss σ2, piena risoluzione) contro i nativi e contro le medie n+0,5. Un interpolato si riconosce solo se la media sintetica (f100+f101)/2 dà circa 1,0 contro sé e circa 0,74 contro i nativi: fai sempre questo controllo.
- **Coda quasi ferma** (grana fra nativi vicini oltre 0,98). La correlazione semplice non separa n da n+1. Confronta invece il profilo: il vettore di correlazione contro f-8…f+8, messo accanto alla riga della matrice sorgente-sorgente.
- **«Scatto» dichiarato da altri senza script.** Misura passo per passo, per regione e con DIS, tagliando la fascia dove il montato aggiunge luce. Il DIS sul quadro intero dà numeri falsi: 24 px contro 7 per colpa delle lampadine.
- **Sagoma indipendente per dire «non toccata».** Prima del numero, fai il controllo positivo. Con capelli scuri su parete scura la soglia di luminanza fallisce: dichiaralo e scrivi «provato solo dentro la sagoma di chi ha prodotto».
- **Numeri in coppia nel rapporto di chi produce** («A / B»). Verifica cosa sono davvero: qui erano sinistra e destra, non i due tagli.
**Evidenza:** montato di uno spot, 24/11:
- t55 = f167,5 (0,887 contro 0,717), coda fino a f189;
- lo scatto dichiarato dal direttore creativo (2,0 / 1,3 px) non è riprodotto: 4,8-4,9 px;
- la sagoma indipendente ha dato 0 nel controllo positivo.

**Quando non vale:** montati senza riparazione di giunte e senza fasce aggiunte. Lì basta la struttura.
**Cliente/progetto:** generale.

## [2026-11-24] Sincrono di un audio di sintesi: gli «attacchi» di chi produce sono spesso sui segnali isolati; sul wav i rivelatori prendono il suono vicino
**Pattern:** leggi nello script dove misura gli attacchi. Se li prende su segnali per evento (prima di tape-stop, taglio e limiter), non sono una misura del file: rifalli sul wav. Usa due rivelatori, soglia (picco −20 dB, fondo +10 dB) e salto d'inviluppo. Dove non concordano, guarda il profilo RMS a finestra che finisce all'istante indicato, ogni 2 ms: una carica che sale fino al colpo, uno «scopre» 1 f prima o una seconda tendina a +28 ms ingannano entrambi. Taralo con un segnale sintetico (la finestra centrata da 4 ms anticipa di 2 ms per costruzione). Per un taglio a fotogramma esatto cerca gli zeri esatti nello stem. Su meno di 3 s lo short-term di ffmpeg resta a −120,7: dillo, non riportarlo. **Per gli eventi a forma d'onda deterministica** (cassa senza click, basso, sub e glide, toni) la prova decisiva è la correlazione con un modello rifatto dalle formule lette nello script, nella stessa banda e in ±1 f. Cade al campione e chiude i casi in cui i rivelatori non concordano. Applica la taratura a ogni riga che la usa: una taratura calcolata e poi ignorata non prova niente. **Riprendere il lavoro di un'istanza ferma:** prima guarda gli orari dei file temporanei. Se ci sono uscite più nuove del rapporto, l'altra istanza può essere viva: non scrivere sopra, controlla.
**Evidenza:** su uno spot, 24/11: otturatore −36 ms con la soglia, +27 ms col salto, 0..+2 ms sul profilo. Il crack dei lampi sta solo 0-2 dB sopra la carica, e il colpo lo porta il sub. Groove a zero esatto al campione 94.000, sull'istante indicato. In circa 20 chiamate, con script scritti apposta. Seconda istanza: la taratura dava −11,56 ms sul basso ma il rapporto diceva «≤ 0,07 f». Col modello: basso tra +0,06 e +0,33 ms (correlazione 0,90-0,93), sub di un evento 0,00 ms contro i +4…+10 dei rivelatori, correlazione 1,000 su un altro evento. La prima istanza si è svegliata e ha chiuso alle 18:33, mentre la seconda leggeva.
**Quando non vale:** eventi isolati su un fondo quieto: lì basta la soglia.
**Cliente/progetto:** generale.

## [2026-11-24] Una correzione di colore «dentro una zona»: misura tutta l'impronta (i pixel diversi dall'originale), non solo la zona che hai disegnato, e misura ogni condizione di un criterio composto da sola
**Pattern:**
- Fuori dal tuo poligono, misura ΔE, tinta e croma rispetto all'originale di ogni pixel cambiato, e la distanza dal bordo. Un poligono tracciato sul rosso visibile sottostima un'impronta sfocata. «Quasi intatti» si scrive solo per la classe di pixel che hai misurato.
- Per ogni soglia nuova di compliance o del CD, controlla subito se il giro consegnato la passa (qui: nessun pixel con C* sopra quello dell'originale + 0,5). Un riempimento a croma costante alza i pixel che nell'originale erano più spenti.
- Un criterio «r > 3g + 10 e C* ≥ 25» esclude i rossi-bruni per la tinta, non per il C*. Riporta il margine di ogni condizione da sola, e la zona più grande se restasse solo il C*.

**Evidenza:** un giro di ritocco consegnato:
- coda fuori dal poligono di 7.303-16.693 px, ΔE fino a 17,6, fino a 53 px oltre;
- la nuova soglia sul C* non passa in quattro fotogrammi (34-901 px, +4,3);
- mano e spill: margine r−3g−10 ≤ −24 con C* 23,9.

**Quando non vale:** correzioni con impronta netta (maschera binaria senza sfumatura).
**Cliente/progetto:** generale (nato su uno spot per un cliente).

## [2026-11-24] Una soglia su un «nucleo» relativo: controlla che chi produce non ne abbia cambiato la definizione fra un giro e l'altro, e misura tutte e due le letture
**Pattern:**
- Quando una riga dice «nel nucleo» (i pixel dove la correzione arriva ad almeno il 50 % del massimo), cerca nello script di misura di chi produce quale grandezza usa: il peso del campo o l'effetto (Δa*b*, ΔE).
- Con una correzione che sostituisce il colore le due letture coincidono. Con una che ruota la tinta solo dove serve divergono: i pixel con peso pieno ma già quasi pelle restano nel nucleo «per peso» e non in quello «per effetto».
- Misura il nucleo con le due letture e riporta il risultato di ciascuna. Se l'esito cambia, la lettura la decide chi possiede la soglia, non tu e non chi produce. Finché non la scrive, il giro è bloccato su quella riga.
- Un nucleo relativo al massimo del fotogramma dipende da un solo pixel: dillo.
- Ricontrolla anche l'etichetta delle grandezze che chi produce chiama «di QA» (anello, decodifica). Qui erano dell'anello del creative director e il massimo era sul quadro intero.
- **Nucleo definito per tinta prima e dopo (tinta nella sorgente < soglia, tinta nel file consegnato ≥ soglia):** prende i pixel di confine spostati di pochi gradi oltre la soglia. Per i pixel che sforano riporta sempre la tinta nella sorgente, il segno di ΔC* e quanti erano già sopra il tetto nella sorgente. Se la correzione li ha spenti, scrivi la domanda per chi possiede la soglia accanto all'esito letterale, non al posto suo. Una tolleranza sul file consegnato può solo togliere pixel: misurala quando l'esito esatto è «non passa».

**Evidenza:** su un giro di correzione a rotazione di tinta. Primo criterio con peso ≥ 0,5: sforo +0,62…+3,32 in tutti e sette i fotogrammi (157-1.269 px, pelle con tinta 40,5-43, C* tolto, secondo criterio = 0). Con Δa*b* ≥ 0,5·max: passa, con i numeri identici a quelli di chi produce (definizione cambiata nello script di misura senza dichiararlo). Primo criterio per tinta: non passa in tre fotogrammi (292/165/109 px), ma tutti i pixel che sforavano avevano una tinta mediana nella sorgente di 38,8-39,8, C* già sopra il tetto nella sorgente e ΔC* sempre negativo.
**Quando non vale:** correzioni a sostituzione piena, dove peso ed effetto sono proporzionali.
**Cliente/progetto:** generale.

## [2026-11-25] Audio, criteri «X dB sotto il picco» e «passa-alto a N Hz»: stessa metrica ai due lati, e lo stesso filtro di chi ha scritto la soglia
**Pattern:**
- Su ogni «RMS ≥ X dB sotto il picco» misura i due lati con la stessa metrica, poi replica quella di chi produce per spiegare lo scarto. RMS contro picco campione regala il fattore di cresta, circa 14 dB su un rumore. Il mixdown mono di una coda di stanza decorrelata ne toglie altri 3,5 circa.
- Su un criterio «con passa-alto a N Hz» cerca nello script di chi l'ha scritto come è fatto il filtro. Un `sosfiltfilt(butter(4))` applica il modulo due volte (−6 dB al taglio, 48 dB per ottava). Un Butterworth a 4 poli applicato come modulo una volta sola dà −3 dB al taglio e 24 dB per ottava. Misura con tutti e due. Se l'esito cambia, la scelta del filtro la fa chi possiede la soglia.
- Prima di chiamare «tono» un picco spettrale, fai i controlli negativi (rumore puro, uno stem rosa) con lo stesso metodo. Il massimo per blocchi sopra la mediana locale dà 11-13 dB anche sul rumore. Decidi con Welch e con un controllo positivo (il giro precedente con il tono).
- Un criterio «ritorno entro X dB» su un suono ritmico si confronta a parità di fase del colpo.
- Quando si rimodella un evento che alimenta un riverbero (saturazione, livello), misura lo stem fotogramma per fotogramma contro il giro prima su tutta la coda, non solo nei fotogrammi che chi ha chiesto la modifica ha indicato. Dividi gli stem musica dei due giri per avere la curva di guadagno del limitatore: è quanto la leva toglie agli altri. Se una riga spettrale sale senza un oscillatore nuovo, misurane la frequenza esatta (può essere un'armonica) e guarda se è sceso il pavimento intorno.

**Evidenza:** uno spot, un giro di revisione, 25/11:
- un criterio di rapporto dopo un intervento: −31,0 nel rapporto, da −13,5 a −16,3 con metrica omogenea;
- un criterio nuovo, lampi contro casse: −0,5 dB con il filtro della QA del 24/11, +2,4 con il filtfilt del direttore creativo;
- un picco ritenuto tonale: 12,9 dB sui blocchi, contro 11,6-13,2 dei controlli sul rumore.
Stesso spot, giro successivo, 25/11: `tanh(3x)` sullo schiocco. Il direttore creativo chiedeva di guardare due fotogrammi, ma la coda di stanza del primo lampo sale di circa +7,5 dB su tutto l'arco di una decina di fotogrammi, e un altro criterio passa da −25,6 a −20,9. Il limitatore toglie −2,8 dB alla musica subito prima dell'arco e −1,6 alla fine, e l'ultima cassa finisce 1,8-2,4 dB sotto quelle del groove. La «riga a 784 Hz» era a 782,4 Hz: la 19ª armonica del Mi basso a 41,2 Hz, più visibile solo perché il taglio delle casse ha abbassato il pavimento.

**Quando non vale:** criteri che fissano per iscritto la metrica e il filtro.
**Cliente/progetto:** generale (nato su uno spot).

## [2026-11-25] Unione rifatta per un ritocco audio piccolo: prova che il ritocco arriva nel file con la differenza dei giri
**Pattern:** quando un mp4 si rifà solo per un ritocco piccolo del suono, il «ritardo 0 e SNR 32 dB contro il wav» passerebbe anche con il wav vecchio, perché l'AAC copre differenze di −35 dB. Calcola la differenza nuovo − vecchio sui due wav e sui due file decodificati, per tratti. Il ritocco c'è se nel tratto atteso energia e correlazione coincidono, e se fuori resta solo il rumore di codifica. Per una riunione con la stessa ricetta bastano poi il diff degli script, il confronto delle foglie del `moov` col giro prima (devono cambiare solo `stsz`, `stco` e la banda dentro `esds` dell'audio) e il manifest normalizzato.
**Evidenza:** uno spot, 25/11. Pettini fra i lampi: la differenza vale −35,3 dB nel wav e −35,2 nel file, con correlazione 0,972; prima di 1940 ms è nulla, dopo i lampi sta sotto −58 dB. L'SNR file contro wav è 32,3 dB, quindi da solo non distingueva il giro precedente da quello nuovo. In 14 chiamate.
**Quando non vale:** ritocchi più forti del rumore di codifica, che già la SNR contro il wav nuovo e quello vecchio separa.
**Cliente/progetto:** generale.

## [2026-11-25] «È cambiata solo una cifra»: si prova rigenerando con la cifra nuova e con quella vecchia
**Pattern:** quando chi produce dichiara una sola modifica a uno script deterministico, rigenera due volte, con il valore nuovo e con il vecchio: se escono i file consegnati e quelli del giro prima, md5 identici, la modifica è quella e basta. Uno stem dichiarato «fermo» può muoversi di centesimi di dB se il limitatore del master è comune a tutti gli stem: non è un cambio nascosto. Un margine misurato con Welch si prova anche spostando i segmenti: il margine vero è il più piccolo.
**Evidenza:** mix di uno spot, 25/11. Il parametro modificato a 0,75 dà la versione consegnata, a 0,985 quella del giro prima, md5 identici; stem d'ambiente +0,014 dB per il limitatore comune; un gruppo di righe con 1,34 dB di margine, 0,72 con i segmenti spostati.
**Quando non vale:** script non deterministici (seme non fisso, dipendenze di versione diverse).
**Cliente/progetto:** generale.

## [2026-11-25] «Fuori dalla modifica è fermo»: scomponi lo scarto in guadagno di master + Δ del limitatore, e ricostruisci gli strati dal testo della ricetta
**Pattern:**
- Quando chi produce spiega un'eccezione allo «scarto uniforme fuori finestra», non accettare la spiegazione a parole. Strumenta la build (salva gli stem prima del master, il guadagno, la curva del limitatore) e scomponi lo scarto per fotogramma in guadagno di master + Δ della curva del limitatore. Se il residuo sta sotto 1-2 LSB, la causa è il master. Guarda dove il limitatore lavorava nel giro prima, non solo dove lavora ora: se il guadagno scende, un evento che prima era compresso ora non lo è più, e sale rispetto al resto.
- Per provare che uno script «segue la ricetta alla lettera», ricostruisci gli strati in modo indipendente dal testo della ricetta e confrontali con la differenza degli stem prima del master. Fai il controllo negativo spostando un taglio di un campione.
- Un criterio «picco ≤ X» che la ricetta misura in mono va misurato anche per canale. Se il margine per canale è piccolo, scomponi strato per strato per dire da dove viene.
- Se un criterio cita misure di un giro precedente (es. «±0,1 su un evento»), controlla su quali eventi valgono: quando cambia la forma di un evento, il suo riferimento non è più confrontabile.

**Evidenza:** uno spot, 25/11.
- Il produttore attribuiva t24-t27 (−0,36 contro −0,60 dB) alla stanza. Era il limitatore del giro precedente che comprimeva l'otturatore t24 (−0,31 dB, rilascio fino a t32), mentre nel giro nuovo non interviene: residuo ≤ 1,04 LSB.
- La ricostruzione dei 5 strati ha dato 1,1e-16; il controllo negativo 0,92.
- Il criterio sul picco: in mono −39,0, per canale −35,4. Viene tutto dalla coda di stanza del lampo 1.
- Il criterio del produttore usa solo il fotogramma del lampo; con la finestra t46-t50 il margine passa da +4,4 a +7,2, perché il terzo colpo dello scatto è il più forte.

**Quando non vale:** build non strumentabili, o master senza limitatore.
**Cliente/progetto:** generale.

### [2026-11-25] Montato con AAC nativo di ffmpeg: la PNS crea un pre-attacco prima di un colpo che segue il silenzio, e il true peak cambia da un decoder all'altro
**Pattern:** l'encoder `aac` di ffmpeg ha la PNS (sostituzione di rumore) accesa di default. Ogni decoder riempie quelle bande con il proprio rumore casuale. Ne seguono quattro cose:
- **pre-attacco di rumore** di 2-3 ms prima di un transiente che arriva dopo un tratto quasi muto;
- **decoder in disaccordo** fra loro: ffmpeg contro CoreAudio, SNR circa 33 dB invece di oltre 130;
- **true peak più alto sui decoder Apple** che su ffmpeg;
- **criteri del tipo «niente prima dell'attacco»** che passano sul wav e cadono sul file.

Cosa fare:
- Sul montato misura true peak e criteri di pre-attacco con **CoreAudio (`afconvert`) e AVFoundation**, non solo con ffmpeg. Sono loro iPhone e Safari.
- Per provare la causa, ricodifica il wav con lo stesso comando: i pacchetti devono risultare identici a quelli consegnati. Poi ripeti con `-aac_pns 0`.
- Correzione: `-aac_pns 0` nella riga di unione.
- Un margine di true peak dichiarato da chi ha misurato solo con ffmpeg non vale per Apple.

**Evidenza:** uno spot, montato e suono, 25/11.
- Criterio di pre-attacco a t46: wav −39,2, file −18,5 con ffmpeg e −20,2 con CoreAudio e AVFoundation, −39,4 con `-aac_pns 0`. Ultimo ms prima del lampo: wav −55, file −24/−27.
- True peak: wav −2,272, ffmpeg −2,170, Apple −2,011 a 16x. Con `-aac_pns 0`: −2,260 su tutti e due.
- Nel giro precedente il fischio a −17,9 copriva il difetto. È emerso quando il suono prima del lampo è diventato quasi silenzio.

**Quando non vale:** altri encoder (`aac_at`, fdk) e tratti senza silenzio prima del colpo. Non provato a bitrate diversi da 320k.
**Confermato sul file rifatto (25/11, 16:05):**
- Con `-aac_pns 0` i tre decoder coincidono (SNR fra loro 136-150 dB). Il criterio di pre-attacco a t46 dà −39,4 su tutti e tre; il true peak −2,258/−2,260.
- Restano 2 ms davanti al colpo, 5-6 dB sopra il wav (picco −42/−43 in mono). È rumore di codifica normale e non è un rilievo se:
  - il criterio dà lo stesso valore del wav;
  - l'errore RMS in quei ms resta vicino a quello del contesto (−52 contro −54).
- Se chi esegue scrive «parte nell'istante della luce», misura la luma per fotogramma: la salita può cominciare un fotogramma prima della luce piena (qui t46, con lo scatto a t47).
**Cliente/progetto:** generale.

### [2026-11-26] Montato da due pezzi codificati a parte e uniti in copia: «identici» a livello di pacchetto è falso, la giunzione si prova con AVFoundation, e gli istanti dichiarati sotto la musica non tengono
**Pattern:** quattro trappole tornate tutte insieme.
- **Pacchetti diversi, slice uguali.** L'unione con concat in copia ripete SPS e PPS in banda in ogni pacchetto: +39 byte (26 + 5 + due campi di lunghezza da 4). Chi scrive «i primi N identici a X» ha ragione sulle slice, non sui pacchetti. Verifica:
  1. separa le NAL per tipo;
  2. confronta solo i tipi 1 e 5;
  3. controlla che l'SPS e il PPS in banda abbiano un solo valore, uguale all'avcC. Se il secondo pezzo ha un SPS diverso, con avc1 i decoder Apple possono ignorarlo: è un rilievo bloccante.
- **Due trappole degli strumenti.**
  - `ffprobe -show_entries packet=pos,size -of csv` stampa i campi nell'ordine interno (size, pos), non in quello chiesto. Usa `-of compact`, che li nomina.
  - `-pix_fmt gray` converte il range (circa 12 punti di scarto). Per confrontare la luma con un altro decoder estrai il piano Y da `yuv420p`.
- **Prova di sistema, non deduzione.** Esegui:
  - un AVAssetReader in 420v su tutti i fotogrammi, con stato completed e piano Y confrontato bit a bit con ffmpeg;
  - un AVPlayer muto a velocità 1 con AVPlayerItemVideoOutput, che conta i fotogrammi visti e legge l'error log.
  Il modello non si conserva: riscrivilo da questa voce.
- **Rivelatore di onset sotto la musica.** Un rivelatore a «−30 dB dal picco del fotogramma» su un mix prende la musica che sale prima di un colpo morbido. Misura l'istante dichiarato sullo stem dell'evento. Se due note dello stesso giro danno istanti diversi (6,500 contro 6,513), la nota che ha usato il mix sbaglia.
- **Livelli da file diversi.** Con due render (160f e 168f), controlla che il numero citato nella nota di unione venga dal render effettivamente montato.

**Evidenza:** uno spot, unione di due scene e suono, 26/11.
- Pacchetti 0/67 uguali, slice 67/67 uguali; SPS e PPS in banda uguali all'avcC.
- Piano Y di AVFoundation identico a quello di ffmpeg su 160/160; AVPlayer ha mostrato 160 fotogrammi in 6,96 s.
- Impatto dichiarato a 6500,458 ms, misurato sullo stem a 6512,5. Livello della seconda scena −24,8 (dato del 168f) contro −24,7 sul file da 160f.
**Quando non vale:** concat con ricodifica, file con un solo pezzo, eventi più forti della musica di oltre 30 dB.
**Cliente/progetto:** generale.

### [2026-11-26] Audio unito: i numeri «al taglio» divergono fra le note perché ognuno usa una sua finestra; la differenza prima del taglio si spiega ricodificando, non deducendo
**Perché:** per lo stesso avvallamento al taglio le note davano tre numeri: −73,3, −75,6 e −77,0 sulla bozza intera, −68,8, −73,2 e −74,9 sull'accorciata. Erano tutti veri, ma su finestre diverse: RMS stereo su un blocco a passo 96, passo 24, passo 1. Allo stesso modo, la differenza negli ultimi 2048 campioni di un tratto copiato (−74,9 / −66,5 dBFS) era rimasta «non spiegata».
**Come si applica:**
- **Prima di confrontare due numeri «RMS su 2 ms»,** leggi nel codice la finestra (canali, passo, allineamento). Poi dichiara una finestra sola e rimisura tutti i file con quella.
- **«Picco dello stem»:** chiedi se è il picco mono o per canale (−12,07 mono contro −10,57 per canale).
- **SNR file/wav:** una nota che non dice come lo calcola non è confrontabile. Scarti di 1,5 dB fra la nota e il QA sono di metrica, non di file.
- **Differenza solo negli ultimi 1-2 blocchi AAC prima di una giunzione:** ricodifica con la ricetta esatta e il tratto dopo la giunzione azzerato (deve tornare identico), poi abbassato di 10 dB (la differenza deve scendere). Questo prova che la causa è la finestra MDCT che vede il pezzo dopo.
- **Un criterio «≤ N dB» fra picchi** si rimisura sul file firmato con tutti i decoder: dopo AAC può spostarsi di ±0,2 dB rispetto al wav, in tutte e due le direzioni.
**Evidenza:** uno spot, unione di due scene e suono, 26/11.
- Con il pezzo dopo la giunzione azzerato la differenza va a −240 dBFS, con il pezzo a −10 dB a −79,4 e −67,9.
- Prima coppia di picchi: 5,93 sul wav, 5,88 dopo AAC. Seconda coppia: 5,76 sul wav, 5,93 dopo AAC.
**Quando non vale:** misure già dichiarate con lo stesso codice condiviso.
**Cliente/progetto:** generale.

### [2026-11-26] «Zona allineata» fra due file: rimisura sugli stessi pixel. Il tool AVF del produttore può non provare il video. `mkdtemp` sporca $TMPDIR
**Perché:** la nota di una prova diceva «muro allineato (+0,25)» con il quadro +2,01. Il +0,25 era una mediana presa su due maschere diverse, una per file. Con la maschera unica il muro saliva di +1,4/+2,1, e sul Y grezzo stava a 36 contro 34 su 16/16 fotogrammi. A chi approva sarebbe arrivato «il muro è uguale». Inoltre i «codici grezzi» erano valori `format=gray`, che converte la gamma tv→pc: non sono il Y. Il binario AVFoundation citato nella nota decodificava solo l'audio. Il rilancio con l'uscita in una cartella temporanea lasciava la cartella di lavoro in $TMPDIR.
**Come si applica:**
- **Ogni confronto di una zona fra due file** si rifà con la maschera di un file applicata a tutti e due. Se il numero cambia, il rilievo è sulla frase, non sul file.
- **«Codici grezzi»:** controlla nel codice se passano da `format=gray` o da un altro scale. In quel caso chiedi l'etichetta giusta.
- **AVFoundation dichiarata:** leggi lo .swift. Se tocca solo l'audio, prova il video con AVAssetReader (Y contro ffmpeg) e con AVPlayer a 1×.
- **Rilancio a freddo:** cerca `tempfile`/`mkdtemp` nello script. Dopo il rilancio sposta la tua cartella da $TMPDIR nella tua cartella di QA; quelle del produttore restano dove sono e diventano un rilievo di igiene.
**Evidenza:** prova di unione di due scene, 26/11.
**Quando non vale:** criteri il cui soggetto è proprio la zona scelta da ciascun file, per esempio una soglia sul muro di quel file.
**Cliente/progetto:** generale.

## [2026-12-01] QA ripreso da un'altra istanza: rileggi la bozza temporanea prima del riassunto, e i numeri delle prove li cerchi nei file, non nella traccia
**Pattern:**
- Il riassunto del lead dava come aperti due controlli (9:16 e movimento ridotto) che la bozza temporanea dell'altra istanza aveva già chiuso. Prima la bozza, poi la lista del lead.
- La traccia salvata taglia le righe lunghe: i numeri di una prova (rete lenta) non c'erano più. Riesegui solo quella prova, con lo script dell'istanza precedente.
- Il server locale dell'altra istanza può spegnersi tra due chiamate. Rilancialo su una porta nuova e verifica per md5 che serva lo staging da giudicare.
- Un fatto vietato (anno, classifica) dentro un testo del cliente ripreso parola per parola non è un rilievo: confronta il paragrafo con l'inventario del sito attuale prima di segnalarlo.
- La scrittura nella cartella del progetto è bloccata dall'hook: il rapporto va in una cartella temporanea e la copia la fa il lead.
**Evidenza:** controllo di QA su un sito di un cliente. 9:16 e movimento ridotto erano già nella bozza. Slow 4G: traccia tagliata, rifatta in circa 20 s. Server sulla porta 4610 spento, rifatto su 4611. Pagina About: 9 paragrafi su 9 uguali all'inventario del sito attuale, compresi l'anno e la classifica.
**Quando non vale:** se la bozza è più vecchia dell'ultimo cambio dello staging (md5 diverso): allora si rifà tutto.
**Cliente/progetto:** generale.

## [2026-12-01] QA sulla sola differenza: senza la copia vecchia, invertila e controlla l'md5; un «sì» di security vale per l'md5 che ha visto
**Pattern:**
- Se nessuno ha conservato il file di prima, togli dal file nuovo la modifica dichiarata (sed) e confronta l'md5 con il manifesto vecchio. Se torna, hai la prova al byte che è cambiato solo quello. Hai anche la versione vecchia da servire accanto alla nuova, per un confronto ai pixel con le stesse impostazioni. Non confrontare con le catture del giro prima: lì cambiano emulazione e fotogramma del video.
- Un link tolto da un blocco diviso da SplitText può cambiare l'altezza (qui −9 px a 390). Allinea dal fondo e guarda affiancato prima di chiamarla regressione.
- «Security ha detto si carica» va letto sull'md5. Se la differenza tocca file dentro l'md5 o nel percorso di carico, il sì vecchio non copre il pacchetto nuovo, anche se le correzioni erano proprio le sue.
- In una cattura `fullPage` scattata con lo scroll in fondo può comparire lo skip link. Prima di segnalarlo, leggi la sua posizione in pagina.
**Evidenza:** differenza di un aggiornamento al sito di un cliente. Tolta la modifica, 3 file su 3 ridanno gli md5 della consegna precedente. A 1440 cambiava solo un riquadro di 63×20 px; a 390 tutto scendeva di 9 px, con contenuto identico. Il via libera di security era su un md5 diverso da quello del pacchetto, in cui era cambiato il modello di .htaccess. Lo skip link stava a −82 px. In circa 25 chiamate.
**Quando non vale:** modifiche non invertibili con una sostituzione (file rigenerati, minificati).
**Cliente/progetto:** generale.

## Da verificare

(ipotesi non ancora dimostrate)
