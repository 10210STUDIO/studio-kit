# Playbook — production-art-director

Memoria professionale. Pattern verificati, non cronache.
Protocollo in ../STUDIO.md. Potare sopra le 150 righe.

## Pattern consolidati

## [2026-10-28] Lab dei Pantone sui siti aggregatori = conversione dell'HEX, non misura

**Pattern:** non calcolare ΔE tra un colore di marca e i "Lab Pantone" di colorxs, pantonetools e simili: per i coated sono l'HEX di schermo riconvertito in Lab D65. Per il CMYK usa i dati di caratterizzazione Fogra (registry.color.org/cmyk-registry/chardata/FOGRA39L.txt, FOGRA52.txt; una riga per ogni combinazione CMYK, es. C0 M100 Y100 K0 per il pieno M+Y) invece di cercare conversioni CMYK di terzi. Senza profili ICC sul Mac (c'è solo Generic CMYK) si leggono Lab dai file .txt.
**Evidenza:** per tre Pantone coated l'HEX pubblicato, riconvertito in Lab D65, coincide al centesimo con il Lab pubblicato: è una conversione, non una misura. Lo stesso pieno C0 M100 Y100 K0 vale FOGRA39 L47/a68/b48 e FOGRA52 L52,6/a56,0/b25,5 (croma 83 contro 62): su carta non patinata un colore saturo perde circa un quarto di croma.
**Quando non vale:** i Lab uncoated (Pantone U) non coincidono con l'HEX e sono probabilmente dati veri, ma si trovano solo copie di terzi. Per un ΔE di stampa reale serve la lettura dello spettrofotometro sul campione stampato.
**Cliente/progetto:** generale.

## [2026-10-29] Foto AI con luce dura leggibile: Nano Banana Pro, e i riquadri si ordinano al rapporto nativo

**Pattern:** per still life e ritratti con una sola luce dura (ombra netta, niente sorriso) in Higgsfield usa `nano_banana_pro` (2 crediti a 2k, 4 a 4k; 1:1, 3:2, 2:3, 4:3, 3:4, 4:5, 5:4, 9:16, 16:9, 21:9). Soul 2.0 e Seedream 5 Pro non fanno 4:5. Prima di generare leggi i riquadri reali del layout e ordina ogni scatto al suo rapporto nativo: per i panoramici estremi (4,5:1) chiedi 21:9 con il soggetto nella fascia centrale e ritaglia, non ritagliare un 16:9. Quattro varianti per scatto e una scelta: circa 177 crediti per 19 scatti finiti.
**Evidenza:** a parità di prompt Soul inventa testo nell'immagine, Seedream dà sorrisi e luce a chiazze, Nano Banana Pro regge luce e ombra. Un 16:9 ritagliato a 4,53:1 perde il 60% dell'altezza e la testa. Il 21:9 con soggetto centrale regge il ritaglio. Nessun seed: le varianti non sono riproducibili.
**Quando non vale:** confronto su due soli prompt per modello. Non verificato per prodotti reali di cliente (serve immagine di riferimento) né per testo leggibile.
**Cliente/progetto:** generale.

## [2026-10-29] Foto AI: controlla i finalisti a pieno formato, la scelta della variante pesa più della correzione colore

**Pattern:** ingrandisci i finalisti prima di scegliere: cunei scuri ai bordi del tavolo, vetri con sagome fantasma, retini e tessuti troppo regolari, fondo che vira da variante a variante (taupe, lilla, verde grigio). Il cuneo si toglie con un ritaglio di pochi punti; la deriva di colore non si corregge bene dopo, si evita scegliendo la variante.
**Evidenza:** su 19 scelte la neutralizzazione del bianco ha mosso i canali meno del 2%. In uno scatto la variante con vetro trasparente aveva una sagoma fantasma, quella con vetro piatto no.
**Quando non vale:** valutazione visiva su una sola serie.
**Cliente/progetto:** generale.

## [2026-10-29] Video hero da Seedance 2.0 su carta piegata: verifica primo contro ultimo fotogramma prima di tenerlo

**Pattern:** estrai inizio, metà e fine (ffmpeg -ss, scale 1200) e confronta la geometria degli oggetti rigidi e l'ombra. Un loop esiste solo se primo e ultimo fotogramma coincidono; un clip di 6 s non lo fa da solo.
**Evidenza:** due clip Seedance 2.0 21:9 (1470x630, 6 s, prompt "carta rigida, solo la luce si sposta") hanno cambiato ampiezza delle pieghe e fatto comparire cunei d'ombra scuri: scartati entrambi, slot lasciato scoperto.
**Quando non vale:** due soli clip, un solo prompt; non provato con image-to-video partendo da un fotogramma approvato né con soggetti non rigidi.
**Cliente/progetto:** generale.

## [2026-10-29] Foto AI per i casi cliente: prima i layout, poi la scelta si fa sul dettaglio ritagliato

**Pattern:** su ogni finalista ritaglia il soggetto a risoluzione piena (crop, poi riduzione a ≤1600 px) e cerca: geometrie incoerenti negli oggetti costruiti (scala, sgabello), vignette grigie o cornici dentro l'immagine (muro a secco inquadrato come foto incorniciata), fondo che vira tra varianti. Le varianti "riempi il fotogramma" (dettaglio) riescono più spesso di quelle con soggetto piccolo nello spazio vuoto.
**Evidenza:** su 35 PNG, 12 slot coperti con zero rigenerazioni; due varianti del muro a secco su tre avevano la foto inscatolata in un bordo grigio, una era a pieno formato.
**Quando non vale:** valutazione su una sola serie e un solo modello.
**Cliente/progetto:** generale.

## [2026-11-01] Foto AI "da reportage" con Nano Banana Pro: un sorgente 21:9 4k serve desktop e telefono, ma le cornici e il testo fantasma vanno tolti a mano

**Pattern:** per slot con ritaglio desktop (2,2:1 / 1,8:1) e telefono 4:5 genera un solo 21:9 4k (6336x2688) con il soggetto nella fascia centrale: il 4:5 centrale dà 2150x2688 (lato lungo ≥ 2400). I 4:5 nativi escono 3712x4608. Nel prompt "no border" non basta: il modello aggiunge comunque cornici bianche o nere di film (4-6% per lato), si tolgono con un trim fisso per file e poi si rifà il 4:5 esatto. Righelli, schede, fogli di musica e tovaglie con segni portano cifre o lettere inventate: ripulisci solo se la regione è una superficie uniforme (filtro mediano 31 + grana gaussiana σ=3 su un poligono interno ai bordi), altrimenti i rattoppi quadrati si vedono a 100% e si scarta la variante.
**Evidenza:** 29 immagini a 4 crediti = 116 crediti; 12 scartate (cornici troppo larghe, una tovaglia del colore vietato dal brand, portauova con posti tagliati, strumenti extra). Il filtro ha pulito un righello ma ha lasciato la grana a chiazze e, con i rattoppi puntuali, blocchi visibili su un secondo.
**Quando non vale:** il rilevatore automatico di margini scambia lo sfondo nero (tende, giacche) per cornice: ha dato falsi positivi su 4 file di 18, va verificato a occhio. Persone di spalle, flash e scene d'insieme reggono; volti, mani nei campi lunghi e strumenti musicali multipli no (un quinto musicista compare ai bordi nel 21:9 largo).
**Cliente/progetto:** generale.

## [2026-11-01] Bozze AI di 12 idee fotografiche (Nano Banana Pro): i difetti di concetto non sono quelli di mano

**Pattern:** su idee costruite su un gesto o su una cosa che non deve leggersi, i difetti arrivano dal concetto, non dalla mano o dal volto. Controlla prima: (1) il gesto richiesto è quello mostrato? ("tirare il colletto" esce come mano sul petto, "portare un peso" come tela appoggiata); (2) il numero di persone nel gruppo (chieste 5, uscite 6, con una testa nascosta contro una guancia); (3) la forma "illeggibile" non diventa una lettera (una banda curva ha fatto una U); (4) un libro bianco passa per rivista solo con dorso piatto e poche pagine. Con il soggetto fuori centro il 4:5 centrale taglia il gruppo: scegli il centro del ritaglio per file, non fisso. Mani e dita a 100% hanno retto in 5 casi su 5.
**Evidenza:** 12 bozze a 4 crediti + 3 rigenerazioni; le tre rifatte (lettera leggibile, quattro blocchi con cifre, due persone che guardano in camera) sono migliorate passando da "lettera enorme" a "banda curva astratta" e da "blocchi" a "cinque blocchi descritti uno a uno".
**Quando non vale:** una sola serie, un solo modello, nessun seed; ogni rigenerazione è un solo tentativo.
**Cliente/progetto:** generale.

## [2026-11-04] Stampa offset: condizioni Fogra e ISO 12647-2 [P]

**Pattern:** per colore in offset non esiste un profilo universale: chiedi allo stampatore la condizione di stampa e scrivila nella scheda di consegna. Sul sito Fogra le condizioni correnti per foglio sono FOGRA51 (carta patinata, «PS 1», profilo PSO Coated v3) e FOGRA52 (non patinata con sbiancanti ottici, «PS 5», PSO Uncoated v3), archivio V1.0 del 23.09.2020. FOGRA39 («PT1/2», carta patinata 115 g/m², profilo ISO Coated v2) è un set più vecchio, nell'archivio FOGRA39-FOGRA60 v2 del 02.06.2024. Dati di caratterizzazione: fogra.org/en/downloads/work-tools/characterisation-data.
**Evidenza:** pagina Fogra letta il 2026-11-04. La pagina avverte che le curve di aumento del punto per FOGRA51/52 «are different from ISO 12647-2:2007». ISO 12647-2:2013 (edizione 3) risulta «to be revised» (stadio 90.92 dal 2025-09-09) e sostituita da ISO/CD 12647-2 in sviluppo (pagina ISO, copia archiviata: iso.org rifiuta le richieste dirette).
**Quando non vale:** non ho letto cosa usa uno stampatore preciso: la pagina Fogra dà le condizioni, non chi le adotta. Digitale, flexo, serigrafia e grande formato hanno altri riferimenti, non cercati. Il «ΔE medio ≤ 3,0» per la certificazione PSO l'ho visto solo in una guida di terzi: non usarlo (vedi Da verificare).
**Cliente/progetto:** generale.

## [2026-11-04] PDF di stampa: livelli PDF/X [P]

**Pattern:** il livello PDF/X lo sceglie lo stampatore; chiedi quale per iscritto. Dalla tabella PDF Association: PDF/X-1a:2003 (ISO 15930-4:2003) = scambio completo, solo CMYK, nessun dato colour-managed, PDF 1.4 senza trasparenza. PDF/X-4 (ISO 15930-7:2010) = scambio completo, dati colour-managed ammessi (Gray, RGB, CMYK), PDF 1.6; PDF/X-4p = profilo ICC esterno. PDF/X-6 (ISO 15930-9:2020) = PDF 2.0.
**Evidenza:** pdfa.org/resource/iso-15930-pdfx letta in copia archiviata (richiesta diretta: 403). La pagina ISO di 15930-7:2010 dice «last reviewed and confirmed in 2026», stadio 90.93, quindi resta corrente.
**Quando non vale:** la tabella dice cosa permette ogni livello, non quale preferire né quale accettano gli stampatori: una frase «X-4 raccomandato, X-1a ancora il più richiesto» l'ho vista solo in un riassunto di motore di ricerca, non sulla pagina: non la considero provata. Se lo stampatore chiede X-1a, il colore va convertito in CMYK prima dell'esportazione.
**Cliente/progetto:** generale.

## [2026-11-04] Imballaggi: Regolamento (UE) 2025/40 (PPWR) [P]

**Pattern:** si applica dal 12 agosto 2026 (art. 71). L'etichetta armonizzata sulla composizione dei materiali (pittogrammi, art. 12(1)) scatta dal 12 agosto 2028 oppure 24 mesi dopo l'entrata in vigore degli atti di esecuzione, «whichever is the latest»: il 2028 è la data più vicina possibile, non certa. Le dichiarazioni ambientali sull'imballaggio (art. 14) sono ammesse solo per proprietà che superano i requisiti minimi del regolamento e devono dire se riguardano l'unità, una parte o tutto l'imballaggio. Gli obblighi sono del fabbricante (cliente o suo fornitore), non dello studio: lo studio chiede al cliente quale marcatura e quale claim sono approvati.
**Evidenza:** testo del regolamento letto su EUR-Lex/Cellar (celex 32025R0040), 2026-11-04: art. 71, art. 12(1), art. 14.
**Quando non vale:** letti solo questi tre articoli. Non letti i requisiti per tipo di imballaggio, le esenzioni e gli atti di esecuzione (pittogrammi non ancora definiti). Un claim «riciclabile» o «compostabile» sul pack va comunque a `compliance-rights-officer` (`ad-claims-disclosure`).
**Cliente/progetto:** generale.

## [2026-11-04] Asset AI in stampa e packaging: si passa da compliance, non si decide qui [P]

**Pattern:** ogni immagine AI che finisce su stampato, packaging o espositore va a `compliance-rights-officer` prima della preparazione definitiva dei file, con: strumento e modello, file originale, prompt, se mostra persone, oggetti o luoghi reali. Lo studio, di norma, usa lo strumento (utilizzatore), non lo fornisce. L'art. 50 dell'AI Act (Reg. UE 2024/1689) si applica dal 2 agosto 2026; il rinvio al 2 dicembre 2026 (Reg. UE 2026/1744, art. 111(4)) vale solo per i fornitori di sistemi già sul mercato e solo per la marcatura dell'art. 50(2): non per chi usa lo strumento. Se il contenuto è un'opera evidentemente artistica, creativa o di finzione, l'art. 50(4) limita l'obbligo alla «disclosure of the existence of such generated or manipulated content in an appropriate manner that does not hamper the display or enjoyment of the work». Le Linee guida C(2026) 5054 (20.7.2026) non sono vincolanti; il Codice di condotta (10.6.2026) chiede metadati firmati e filigrana e non nomina C2PA.
**Evidenza:** EUR-Lex/Cellar, 2026-11-04.
**Quando non vale:** non so se un'immagine AI su una scatola o una brochure ricada nell'art. 50(4) né in che forma vada dichiarata su carta: è la domanda per compliance, non una regola che ricavo. Il testo del packaging resta del cliente (vedi PPWR sopra).
**Cliente/progetto:** generale.

## [2026-11-04] Conservare l'originale AI con i suoi metadati [P]

**Pattern:** archivia accanto al file di stampa l'originale scaricato, senza ricodificarlo, con modello e prompt. La specifica C2PA corrente è la 2.5 (spec.c2pa.org). La documentazione C2PA dice che i metadati di provenienza si possono togliere (§7.2.3 dell'explainer): per questo esistono i Content Credentials «durevoli», con filigrana e impronta.
**Evidenza:** verifica del 2026-11-04: le specifiche non lo dicono, ma la misura sì: misurato il 2026-11-04 con `c2patool` 0.28.4: il sorgente Seedance ha un manifesto C2PA valido (firma non nella lista di fiducia di c2patool), il master ricodificato con ffmpeg non ha più nessun manifesto («No claim found»); vedi playbook di ai-film-director. Sulle immagini per la stampa non ancora provato.
**Quando non vale:** non provato se la conversione RGB→CMYK e l'esportazione in PDF/X mantengono il manifesto: per saperlo serve un file vero e `c2patool` (vedi Da verificare). SynthID è verificato solo per le API Google, non per le uscite passate da Higgsfield.
**Cliente/progetto:** generale.

## [2026-12-15] Marchio inciso su un render AI: si calibra sulle parti satinate della stessa foto

**Pattern:** quando si compone in locale una marcatura laser opaca su un render, il L* delle lettere si confronta con le parti satinate della stessa immagine (pulsanti, griglie). Le lettere stanno qualche punto sotto, perché la laser diffonde meno di una spazzolatura. Il fondo va misurato sul master, perché il valore scritto nella direction può essere sbagliato. Se sulla macchina non c'è un renderer SVG (niente cairosvg, rsvg, magick, matplotlib), si leggono i tracciati assoluti, si riempiono pari-dispari con i poligoni di PIL a 8× e si riducono. PIL non sfoca le immagini float: serve una gaussiana in numpy.
**Evidenza:** in un giro di revisione per un prodotto di un cliente, la direction creativa indicava un fondo a L* 34-50, mentre sul master era a L* 14,5. Lettere a L* 64,8 contro pulsanti satinati a 73-77: stacco di 50 L*, lettura credibile al 100% e al 300%. Lo script controlla che non cambi nessun pixel fuori dal riquadro del logo.
**Quando non vale:** viste in tre quarti (serve un'omografia) e facce con riflessi strutturati, dove un riempimento uniforme si legge come un adesivo.
**Cliente/progetto:** generale

## [2026-12-15] Blockout Blender: interferenze e simmetria si misurano nello script, non si leggono dal PNG

**Pattern:** quando qualcuno vede un contatto in una vista prospettica (es. leva che «tocca» la cinghia), si costruisce un BVHTree in coordinate mondo per ogni pezzo (`BVHTree.FromPolygons` dai vertici valutati × `matrix_world`; `FromObject` è in coordinate locali) e si fa `overlap` lungo tutta la corsa (qui 0-110° a passi di 5°), escludendo solo i contatti voluti (mozzo sul fianco). Distanza minima con `find_nearest` nei due sensi. Simmetria: insieme dei vertici arrotondati a 0,01 contro il loro speculare. Tutto come `assert`, così lo script si ferma. Un raccordo concavo dietro una faccia sporgente in tre quarti si vede sempre su un lato solo: si aggiunge una vista frontale dall'alto invece di deformare la geometria.
**Evidenza:** blockout di un prodotto per un cliente: leva-cinghia 34,6 mm (la sovrapposizione in una delle viste renderizzate era solo prospettica), leva abbassata-frontalino 11,6 mm, frontalino 0 vertici senza specchio.
**Quando non vale:** `overlap` trova le intersezioni fra superfici, non un pezzo tutto dentro l'altro; le distanze dai vertici sovrastimano un po' su mesh rade.
**Cliente/progetto:** generale

## [2026-12-15] Leva sul fianco: il varco dal frontalino si cerca spostando il perno, non si stima

**Pattern:** quando un rilievo chiede insieme un braccio corto, uno sbalzo minimo e un varco minimo dalle parti fisse, conviene mettere il perno come variabile e fare uno sweep in una copia dello script che esce prima dei render (circa 1 s a prova). Si misura il varco minimo su tutta la corsa (`find_nearest` nei due sensi a ogni passo di 5°), insieme alla distanza dalla cinghia. Il primo valore che passa è il limite; nel file si mette quello con qualche mm di margine. Un pomolo che a riposo sta sopra la parete e che, abbassato, scende accanto al fianco deve stare tutto fuori dal piano del fianco: lo sbalzo «≤ 8» vale per il mozzo incassato, non per tutta la leva.
**Evidenza:** su un prodotto, leva da 72 con corsa di 110°. Varco misurato con il perno a Y 75: 17,7; a 110: 11,4; a 130: 21,6; a 135: 25,5; a 140: 29,7 (scelto). Leva-cinghia sotto 10 mm fra Y 110 e 130. Anche un raccordo convesso tangente al fondo di un prisma ha generato lamine asimmetriche nel boolean (56 vertici senza specchio): abbassando il centro di 0,3 il taglio attraversa il piano invece di sfiorarlo, e gli asimmetrici scendono a 0.
**Quando non vale:** la soglia di 25 mm era un ordine di grandezza dato dal CD e non è stata letta sulla norma. Le distanze sono misurate sui vertici.
**Cliente/progetto:** generale

## [2026-12-15] Blockout: simmetria con tolleranza (KDTree) e raggio variabile spazzato, non a peso di bevel

**Pattern:** il controllo di simmetria si fa con `mathutils.kdtree.KDTree` (speculare entro 0,01), non arrotondando i vertici. Un raggio che varia lungo uno spigolo (es. R 6 → R 1,5 su un arco) non si fa con `bevel_weight_edge` diverso per lato. Si sottrae invece un solido spazzato lungo il profilo: un anello per stazione, cioè l'angolo fuori dal quarto di cerchio, con raggio R + 0,02 perché il taglio attraversi i piani. Su uno spigolo convesso in pianta servono due spazzate separate, prolungate in aria, che si incontrano a mitra. Il booleano esatto lascia nella mesh i triangoli del cutter, e questo rompe la simmetria. Per evitarlo si triangola a mano con diagonali speculari, con la stazione centrale a x = 0, e i due lati si sottraggono nello stesso oggetto.
**Evidenza:** in una prima versione con peso graduato, il rilievo mostrava un segno d'ombra visibile. In una versione successiva il peso lineare per lato sposta i punti d'incontro di circa Δw/sinθ ≈ 3 mm e sporge 0,19-0,30 davanti alla faccia. Ruotando la sezione attorno allo spigolo, il solido si autointerseca e il frontalino risulta vuoto. Lasciando le diagonali a Blender restano 84-135 vertici senza specchio. Con spazzata, mitra e diagonali speculari: 0 vertici asimmetrici, salto di 0,094 fra stazioni, vista di controllo pulita.
**Quando non vale:** il punto d'attacco sulla faccia esce 0,25 sopra il nominale per via del +0,02. Non è verificato per l'export CAD.
**Cliente/progetto:** generale

## [2026-12-15] Blockout: pianta curva con raccordo variabile = stazioni lungo il perimetro, non bevel; raggi diversi per spigolo = bevel a peso classificato sulla mesh tagliata

**Pattern:** un volume con pianta curva (es. una D a superellisse) e un raccordo alto che varia lungo il perimetro si costruisce per stazioni. Ogni stazione è un punto in pianta con la sua normale, più una sezione (raccordo basso + verticale + raccordo alto) spostata verso l'interno; il volume si chiude con due n-gon per cielo e fondo. Lo spazio fra le stazioni va stretto dove il raggio varia, così il salto fra due stazioni resta ≤ 0,1. Il raggio in una stazione dev'essere minore del raggio di curvatura in pianta, altrimenti la sezione si rovescia: va messo un assert che controlli il prodotto scalare fra il cielo e la base. Per avere raggi diversi su un pezzo tagliato, dopo il boolean si assegna `bevel_weight_edge` spigolo per spigolo, in base alle coordinate dei vertici: 0 dove si posa un altro pezzo. Si usa un bevel a peso con larghezza = raggio massimo e lo si applica. L'ombreggiatura liscia va solo sulle facce curve: su facce piane grandi accanto a raccordi lascia striature.
**Evidenza:** in un prodotto per un cliente, serbatoio a D con R 2,5 → R 20 in 40 mm: salto 0,0875, G1 alla fuga 0,0°, capacità 1,891 l (n = 2) e 2,036 l (n = 2,5). Il controllo «pareti ferme sotto il piano» falliva sul raccordo concavo R 3 negli angoli del labbro: la zona controllata va ristretta del raggio. `shade_smooth` + `set_sharpness_by_angle` su pareti e piano hanno lasciato striature in una delle viste di controllo.
**Quando non vale:** con un raccordo maggiore dello spigolo in pianta (lì va ridotto); per l'export CAD questa mesh non è controllata.
**Cliente/progetto:** generale

## [2026-12-15] Leva «come la macchina di riferimento»: misura le foto ufficiali di lato prima di stimare

**Pattern:** quando il cliente chiede «come quella macchina», si scaricano le foto prodotto ufficiali nello scratchpad, solo per guardarle, e si cancellano a fine lavoro. Spesso il JSON pubblico del negozio (`/products/<handle>.json`) elenca tutte le viste, compresa quella di lato. Dalla foto si misurano in pixel il perno, la lunghezza e l'angolo a riposo, scalati su una dimensione dichiarata. Il verso della corsa si legge sul manuale ufficiale. Poi la lunghezza si fissa con una prova dei varchi (variabile d'ambiente che esce prima dei render).
**Evidenza:** su un progetto per un cliente, dalla foto la leva risultava chiusa a 27-29° sotto l'orizzontale, mentre il brief per ripiego diceva «in su». Dal manuale: «si spinge in basso fino allo scatto». Varco del pomolo con la leva da 85, 90, 95, 100: 19,1, 22,8, 25,1, 27,6. L'altezza del perno non conta.
**Quando non vale:** la corsa vera quasi mai è pubblicata: va dichiarata come stima.
**Cliente/progetto:** generale

## [2026-12-15] Blockout Workbench: toni diversi su facce parallele = normali interpolate, non materiale; si risolve con WEIGHTED_NORMAL

**Pattern:** se due facce con la stessa normale escono con tono diverso nel render Workbench, controlla prima `corner_normals` e volume con segno (normali giuste), poi lo smooth: una faccia lunga liscia accanto a raccordi prende normali inclinate e si schiarisce. Rimedio: `shade_smooth()` + `set_sharp_from_angle(35°)` + modificatore `WEIGHTED_NORMAL` (FACE_AREA, keep_sharp) su tutti i pezzi, non applicato. Per un pezzo in lamiera i raccordi si fanno costanti con raggio in pianta > raccordo di sezione (altrimenti la sezione si rovescia).
**Evidenza:** in un blockout di prodotto, in una vista di controllo il serbatoio liscio risultava più chiaro della parete piatta (stessa normale, CD 85 rilievo 3). Nella versione successiva con normali pesate: 79 contro 76 su 255 (differenza solo di materiale); serbatoio R 10 in pianta con raccordo alto R 8: 0 sezioni rovesciate.
**Quando non vale:** Cycles/Eevee con mappe di normali o mesh destinate a CAD (lì i modificatori di resa non servono).
**Cliente/progetto:** generale

## [2026-12-15] Bevel a peso: un raggio che cambia lungo uno spigolo si fa con un taglio di servizio, e la transizione va dove non si vede

**Pattern:** per avere due raggi diversi sullo stesso spigolo (es. R 3 sotto, R 2,49 sopra) si taglia la mesh con `bmesh.ops.bisect_plane` prima del bevel e si dà il peso per segmento. Il bevel non fa un gradino: raccorda i due raggi su tutto il segmento fra due vertici, con una rigata che non è un arco. Quindi servono due tagli. Il tratto di transizione va messo dove resta nascosto, mentre il tratto in vista ha tutti e due i capi allo stesso raggio ed esce esatto. Agli spigoli nuovi creati dai tagli, sulle facce piane, va dato peso 0. Il taglio va fatto su tutta la mesh: se lo si limita a una faccia nascono T-junction e il bevel sbaglia di 1 mm. In cambio il bevel ritassella gli angoli della faccia tagliata, di qualche decimo: va misurato confrontando il .blend nuovo col vecchio (`libraries.load` + BVH nei due sensi), non dato per invariato.
**Evidenza:** su un prodotto di un cliente, alla fine dei labbri della parte superiore. Con un solo taglio a 220 lo scarto dal mezzo tondo era 0,10. Con i tagli a 220 e 230 era 0,067 nella parte in vista (il quarto davanti largo 2,65 contro 2,49). Il taglio limitato alla faccia interna ha dato uno scarto di 1,03. Gli angoli al piede si sono spostati di 0,37 mm. Tutti gli altri pezzi sono rimasti identici al vertice.
**Quando non vale:** quando lo spigolo è tutto in vista. Lì il raggio variabile si fa per stazioni o con una spazzata (voci sopra), non con il peso.
**Cliente/progetto:** generale

## [2026-12-15] Blockout: il bevel «a soglia d'angolo» dopo una spazzata può essere azzerato dal clamp; si controlla sulla mesh valutata

**Pattern:** un modificatore BEVEL con clamp overlap (default) messo dopo un taglio booleano che lascia segmenti di pochi centesimi (spazzate di raccordo) riduce la larghezza a quasi zero su tutto il pezzo, senza errori. Il raggio voluto va fatto prima dei tagli, sul prisma semplice, con `bevel_pesi` sugli spigoli scelti; i bordi già spazzati si chiudono con un'altra spazzata che si incontra a mitra. Verifica: coordinate dei vertici valutati vicino allo spigolo (se ci sono solo i due estremi, il bevel non c'è). Un bevel a pesi diversi su un pezzo simmetrico intero può dare giunzioni d'angolo non speculari: si fa metà, bevel, poi `bmesh.ops.mirror` con fusione a X = 0 e il controllo `is_manifold`.
**Evidenza:** in un prodotto di prova, il pezzo frontale aveva 2275-2367 vertici con clamp attivo o no, ma nessun vertice di bevel sugli spigoli dritti (era così anche nella versione precedente). Con il bevel a peso prima dei tagli l'R 1,5 sul filo c'è, con 0 vertici senza specchio. Un altro pezzo simmetrico con bevel sul pezzo intero: 52 vertici senza specchio; per metà e specchiato: 0.
**Quando non vale:** pezzi senza tagli booleani a segmenti corti; con clamp disattivato il bevel invade le facce vicine (vertici sotto Z 118 nella prova).
**Cliente/progetto:** generale

## [2026-12-15] Blockout: smusso obliquo su pezzi già raccordati = traslazione di Z lineare in Y, non boolean + nuovo raccordo

**Pattern:** per inclinare la cima di un pezzo che ha già raccordi spazzati (cappello R 6 → R 1,5), lo si costruisce piatto alla quota alta. Poi si spostano solo i vertici sopra una soglia, di `z_linea(y) - quota_alta`. Se lo spostamento è lineare in Y su tutto il pezzo, la trasformazione è affine: le facce restano piane, le verticali restano verticali (cambia solo Z) e i raccordi restano tangenti. La soglia deve stare fra i vertici fermi più alti e i più bassi della fascia da spostare. La discesa massima non deve scavalcare i vertici sotto. Sui pezzi con piega (tratto inclinato, poi piano) serve prima un `bisect_plane` a Y della piega. Lo spostamento va fatto prima del bevel a peso, con la classificazione «in cima = z ≈ z_linea(y)» e con gli spigoli complanari forzati a 0 (`calc_face_angle` < 1°). La linea si verifica con raggi dall'alto. I vertici di un cilindro stanno solo ai capi, quindi la sua posizione rispetto a una linea va campionata lungo l'asse.
**Evidenza:** su un prodotto di un cliente, taglio 210 → 240 a Y 88. Scarto dalla linea 0,000 in 18 punti; frontalino con 0 vertici senza specchio. Il controllo leva-linea fatto sui vertici dava 34,1 fisso (mozzo); campionato lungo l'asse dà 1,7 a +20°.
**Quando non vale:** spostamenti non lineari sul pezzo (il raccordo si deforma), o fasce in cui la discesa supera lo spessore della fascia.
**Cliente/progetto:** generale

## [2026-12-15] Blockout: specchiare un pezzo con fori sull'asse = bisect + mirror + remove_doubles + dissolve_degenerate; basi render confrontabili = camere rilette dal JSON

**Pattern:** per avere una sede o un taglio simmetrici su un pezzo già forato, si taglia un solo lato, poi `bisect_plane` a X 0 con `clear_inner`, `bmesh.ops.mirror` (asse X, merge 0,001), quindi `remove_doubles` e `dissolve_degenerate`, e si chiude con un assert `is_manifold` su tutti gli spigoli. Se un foro cade sull'asse, senza gli ultimi due passaggi restano spigoli doppi. Quando si rifà una base per il render AI dopo una modifica, le camere non si ricalcolano sul soggetto (l'inquadratura cambierebbe): si rileggono posizione, rotazione, shift e obiettivo dal JSON della versione prima, con un assert sul margine. Uno sgancio «a slitta» si verifica come sequenza di stati: agganciato e alzato di 1 deve toccare; scorso a passi di 0,5, poi alzato, non deve toccare.
**Evidenza:** prova sul blockout di un prodotto per un cliente. Con i tagli fatti sui due lati, il piano aveva 9 vertici senza specchio nella zona delle guide; con bisect e mirror ne aveva 6 non-manifold sul foro a X 0; con remove_doubles e dissolve_degenerate ne restano 0 e 0. Lo sgancio con la zona d'ingresso lunga 10,5 urtava sfilando a 2-3 mm (faccia complanare al labbro); con 11,5 e una corsa di 11 non ci sono urti.
**Quando non vale:** pezzi non simmetrici per progetto; camere che vanno cambiate di proposito (lì si ricalcola e si dichiara).
**Cliente/progetto:** generale

## [2026-12-15] Blockout: varianti di un pezzo = wrapper che aggancia lo script base, non una copia; misure d'area dai triangoli

**Pattern:** per provare N varianti di un pezzo su un blockout già validato, non si copia lo script da 2000 righe. Un wrapper legge il sorgente, applica sostituzioni con `assert src.count(old) == 1` (ogni aggancio deve esistere una volta sola) e lo esegue con `exec`, passando la variante come globale. Così tutti gli assert del base girano sulle varianti, e una whitelist dentro `render()` limita le viste. Un pezzo «torto» o rastremato si costruisce a sezioni (stesso numero di punti, poi loft); la faccia finale inclinata si ottiene con una traslazione in s che dipende da y, applicata solo alle ultime stazioni. Aree e baricentri delle zone di materiale si calcolano su `loop_triangles`: `polygon.center` è la media dei vertici, e su un n-gon con raccordi sposta il baricentro di 2 mm. L'area visibile da una camera si ottiene con `scene.ray_cast` dalla camera al centro di ogni triangolo. Due facce complanari (leva a filo del mozzo) a 1 m di distanza fanno z-fighting anche a 0,05: serve far rientrare la faccia di 0,3.
**Evidenza:** su un progetto di prodotto, 3 leve più la paletta di confronto, 7 s a variante, nessuna copia della versione precedente dello script (md5 invariati). Il baricentro del cuoio della paletta era 41,4 con `polygon.center` e 43,4 con i triangoli (la direzione creativa stimava 43,9). La sagoma nera di una variante aveva macchie grigie fino a un rientro di 0,3.
**Quando non vale:** quando la variante cambia la struttura dello script base (nuovi pezzi fissi, nuovi assert). Lì serve una nuova versione.
**Cliente/progetto:** generale

## [2026-12-15] Blender headless: errori Python con exit 0, e `materials.clear()` azzera gli indici delle facce
**Pattern:** con `blender -b -P` un traceback (anche un assert) esce con codice 0: usa sempre `--python-exit-code 1`, altrimenti uno script batch scrive «ok» su un run fallito. Per ricolorare un oggetto con più materiali si sostituisce slot per slot sul posto (`me.materials[i] = m`): `me.materials.clear()` + `append` riporta tutte le facce all'indice 0 e l'oggetto esce di un solo colore.
**Evidenza:** in un progetto, su una tavola delle proporzioni, lo script di lancio stampava «ok» con un AttributeError nel log; una leva (acciaio + cuoio nello stesso oggetto) usciva tutta grigia nel beauty Cycles (indici dopo clear: solo 0; prima 6422/3540). Lo stesso difetto era in una versione precedente del render di base: tutti i pezzi a più materiali erano di un solo colore.
**Quando non vale:** materiali collegati all'oggetto (`slot.link == 'OBJECT'`): lì si assegna `slot.material`.
**Cliente/progetto:** generale.

## [2026-12-15] Proporzione «nel quadro» e ribaltamento: si misurano sul modello, e un appoggio tolto pesa più di un'altezza
**Pattern:** quando una direction stima W/h nel quadro con (L cos az + P sin az) / (H cos el), si rifà sul modello con il riquadro proiettato dei vertici. La formula omette il top visto di scorcio, (L sin az + P cos az) sin el, che abbassando l'elevazione si accorcia e annulla gran parte del guadagno. Per il ribaltamento sotto una leva: forza perpendicolare alla faccia di spinta (asse locale della leva, non la media delle normali di un cuoio che fa il giro), provata su tutta la corsa, momento attorno alla linea d'appoggio vera, cioè il filo del piedino o un cassetto che poggia sul piano. Le masse si prendono come forbice da una fonte e si scrivono come stima.
**Evidenza:** su un prodotto, passando dalla camera di partenza a una camera nuova: W/h da 0,806 a 0,794 (−1,5%), non il −9% stimato. Nella prova di ribaltamento, senza i pattini del cassetto la forza critica passa da circa 119 N a circa 6 N a 5 kg, mentre il sollevamento di 6 cambia il braccio solo dell'1,2%.
**Quando non vale:** misure di sagoma percepita (solo facce verticali) scelte di proposito dal CD; carichi dinamici o attrito basso (la macchina scivola prima di ribaltarsi).
**Cliente/progetto:** generale

## [2026-12-15] Blockout: «invisibile attraverso una luce» si calcola sulla corda, non sulla larghezza; e i pezzi si spostano dalla loro posizione
**Pattern:** prima di promettere 0 raggi su un pezzo visto attraverso una luce di gioco g attorno a un cilindro di raggio r, calcola la corda tangente 2·sqrt(2·r·g) e confrontala con la profondità fino al pezzo, d/tan(elevazione). Se il pezzo da nascondere è proprio quello su cui poggia il cilindro, sotto la luce un risvolto non ci sta: o si alza il pezzo che si sfila (fornitore) o serve una guarnizione a contatto. In questo caso stringi la luce, misura con una griglia fitta sul pezzo (area in mm²) e dichiaralo. Due trappole: un cutter cilindrico a n lati lascia la corda a r·cos(π/n), quindi per un gioco minimo si usa r/cos(π/n); e gli oggetti creati con `cyl(..., loc)` hanno `location` ≠ 0, quindi in uno sweep si sposta `location0 + delta`, non si assegna `(0, dy, dz)`.
**Evidenza:** su un prodotto per un cliente, luce 0,8 → 0,5 con risvolto: sulla griglia standard i raggi da 1/1/2 (+2 dall'alto) scendono a 0/0/2. Con la misura fitta restano 2-6 mm² nelle viste a 18-22°, perché la corda di 10 mm scende di 4 a 22° e la profondità è 1,4. Con il cutter a 96 lati il gioco era 0,49 e l'assert ≥ 0,5 falliva. L'estrazione con location assoluta dava urti finti già a dy 0.
**Quando non vale:** luci su facce piane, dove la profondità vince sulla larghezza.
**Cliente/progetto:** generale

## [2026-12-15] Wrapper su wrapper: i globali del sorgente eseguito sovrascrivono i tuoi; le stime «a catena» si misurano prima
**Pattern:** quando un wrapper esegue con `exec` uno script che a sua volta esegue un altro sorgente nello stesso namespace, ogni nome globale del sorgente più vecchio (qui `TOP = "A"`, `PRESA`, `S`) sovrascrive in silenzio le variabili del wrapper. Prima del primo giro si fa un grep delle assegnazioni di ogni nome nuovo nei due sorgenti e si rinomina (suffisso di versione). Una stima del CD costruita a catena di rapporti («2,203 × 217/229 × 64,6/61,6») può contare due volte una modifica già entrata nella versione base. Prima di modellare si misura con il modo rapido dello script (qui un flag di sola misura, 1 s) e si cerca la quota che tiene il vincolo. Gli assert ereditati che campionano fino a una quota fissa (il fianco «fino a z_vis − 2») vanno riletti quando la sagoma cambia (due quote): il raggio sopra il dorso basso colpisce cintura e tazzine e ferma lo script per un motivo che non è un difetto.
**Evidenza:** in un progetto di prodotto, `TOP` del wrapper diventava "A" dopo la costruzione; `PRESA` era una stringa. Serbatoio con dorso a 250: stimato 2,19 l, misurato 2,097 (servono 67,5 di profondità, 2,174). Il controllo ereditato si fermava con 72 raggi sulla cintura a Z 252-254.
**Quando non vale:** script eseguiti con un dizionario di globali separato (`exec(src, {})`).
**Cliente/progetto:** generale

## [2026-12-15] Fascia nera sul blockout: prima si guarda il materiale della faccia, poi la geometria
**Pattern:** quando un rilievo dice «quella fascia è nera», nel `.blend` si contano le facce del pezzo nella zona, raggruppate per slot e normale, prima di toccare la geometria. Il booleano EXACT assegna alle facce nuove il materiale del cutter: se i cutter sono «grafite», ogni spigolo tondo fatto per taglio esce nero. La cura sta nel materiale: le facce esterne (con la normale rivolta fuori) tornano al materiale del pezzo, mentre la parete della fuga (rivolta verso l'interno) resta scura. Dopo si mettono due assert: nella zona non resta grafite, e la fuga ne ha ancora. Lo stesso difetto va cercato su tutti gli spigoli fatti con lo stesso cutter. Se un pezzo cresce (un tappo), gli assert a raggi con quote fisse (H) vanno riletti contro il profilo locale.
**Evidenza:** su un prodotto per un cliente, la «cornice nera» del frontalino era lo spigolo R 10 del corpo, 48 facce grafite; lo stesso valeva per gli spigoli dietro le guance (22) e per la piastra (78). Il tappo Ø 50 ha fatto scattare un assert a raggi a Z 248 sopra la spalla R 18, che nei top a due quote usava ancora H 262.
**Quando non vale:** quando il cutter ha il materiale del pezzo, o quando la zona scura è davvero una rientranza (in quel caso si guarda la profondità sulla mesh).
**Cliente/progetto:** generale

## Da verificare

(ipotesi non ancora dimostrate)
