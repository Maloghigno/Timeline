# Appunti: Il Signore degli Anelli (da Isildur alla Terza Era) per la timeline di esempio v3

Dati per la demo [`v3/demo/lotr.json`](../v3/demo/lotr.json). Stesso metodo di [`westeros.md`](westeros.md): date solo da fonti consultate, scelte dichiarate, dubbi segnati.

## Scelte di datazione (concordate il 9/12/2026)

- **Scala:** l'**anno 0** è la fine della Seconda Era (S.E. 3441: Isildur taglia l'Anello a Sauron). Terza Era (suffisso «T.E.») = anni 1–3021; Seconda Era = anni negativi (S.E. M diventa M − 3441). Le schede riportano la data originale. L'asse mostra «−300 T.E.», che è brutto ma onesto; l'editor accetta già anni negativi.
- **Finestra:** da −322 (S.E. 3119, limite sinistro convenzionale: era la nascita di Elendil, uscito dalla demo) a 3021. La forgiatura dell'Anello (S.E. 1600, anno −1841) è fuori scala: si spiega nella scheda di Sauron.
- **Predecessori:** per ogni re famoso solo il predecessore diretto, non le liste complete: Thengel (→ Théoden), Arador (→ Arathorn II), Thráin II e Thrór (→ Thorin), Eärnur (→ Aragorn, ultimo Re di Gondor), Ecthelion II (→ Denethor II). Le tabelle complete di re di Gondor e Arnor, Sovrintendenti, Dúnedain e re di Rohan sono state lette ma non usate.
- **Immortali** (Elfi, Sauron): la barra parte dal limite sinistro (−322) se la nascita è anteriore o non datata. Eccezioni con anno documentato: Arwen (241), Elladan ed Elrohir (130), Gandalf, Saruman e Radagast (verso il 1000, arrivo degli Istari, Appendice B).
- **Chi salpa nel 3021** (Frodo, Bilbo, Gandalf, Elrond, Galadriel): **non muore**, la barra è aperta (correzione del 9/12: prima finiva al 3021 e sembrava una morte).
- **Chi vive oltre il 3021:** barra aperta; la scheda dice che la fine è nella Quarta Era (Q.E.).
- **Nascite stimate (ipotesi di Federico, 9/12/2026):** **stime, non dati delle fonti**. Orchi: vita supposta di 100 anni (mai meno di 40), o il limite della fonte se più basso: Azog 2699 (limite: prima del 2790), Bolg 2799 (limite: prima del 2799), Grishnákh, Uglúk, Shagrat e Gorbag 2919. Bard: 30 anni quando uccide Smaug, quindi nato nel 2911. Il Re stregone resta al 1300 (fondazione di Angmar): la sua nascita («prima della S.E. 2251», anno −1190) allargherebbe la scala di 900 anni.
- **Anno non dato:** la barra parte dal primo anno documentato (stessa regola di Westeros) e la nota a piè di pagina della timeline lo spiega (non le schede dei personaggi). Casi: Smaug (2000, «presumibilmente nel terzo millennio della Terza Era»), Re stregone (1300, fondazione di Angmar), Dori, Nori, Ori, Bifur, Bofur, Bombur (2763, primo anno possibile dell'intervallo 2763–c. 2814). Gli orchi del 3019 hanno la sola morte nota: vedi sopra.
- **Óin:** la fonte dice «forse nel 2994 o dopo»; l'anno 2994 è **dedotto** dal Libro di Mazarbul e dalla tomba di Balin a Moria. Per Balin e Ori il 2994 è nelle fonti. Dori, Nori, Bifur, Bofur e Bombur non compaiono nella spedizione di Moria: nessuna deduzione possibile, barra aperta.
- **Layout per gruppi (9/12/2026):** niente fasce per livello (la Compagnia compariva spezzata in cinque fasce): ogni gruppo è un blocco, al massimo due gruppi per personaggio; chi non ha gruppo si dispone accanto agli altri senza gruppo della stessa categoria. Il gruppo della Compagnia è `compatto`: i nove membri stanno nello stesso blocco, anche Gandalf, Aragorn e Boromir. Il campo `livello` resta supportato nel codice ma la demo non lo usa.
- **Tolti su richiesta (9/12/2026):** il gruppo L'Ultima Alleanza con Elendil e Anárion (restano Isildur, primo portatore dell'Anello, e Gil-galad), Thranduil, Gothmog; i fili «La stirpe dei Sovrintendenti», «La morte di Smaug» e «I re della Marca»; «Da Isildur ad Aragorn» è tornato come «La spada di Isildur». Bard ha il campo `vicino: smaug`: sta accanto a Smaug senza filo. I Rohirrim sono arancione scuro (#b5541c).
- Nomi italiani: da controllare sulle edizioni (Samvise, Peregrino Tuc, Thorin Scudodiquercia, Dáin Piediferro, Meriadoc Brandibuck, Re stregone di Angmar, Bard l'Arciere).

## Fonti

- [Tolkien Gateway](https://tolkiengateway.net): pagine dei singoli personaggi (infobox), [Appendix B](https://tolkiengateway.net/wiki/Appendix_B) e le pagine dei re (Gondor, Arnor, Rohan), dei Sovrintendenti e dei Dúnedain.
- [Tolkien Encyclopedia, Third Age](https://valarguild.org/tolkien/encyc/events/timeline/Third_Age.htm) e [Great Years](https://valarguild.org/tolkien/encyc/events/timeline/Great_Years.htm): citano l'Appendice B anno per anno.
- Il sito *Fandom* e le pagine fan non sono usati per le date.
- Pagine lette il 9/12/2026. Ricerca strutturata con l'agente Firecrawl sulle infobox di Tolkien Gateway per i personaggi aggiunti (nani, orchi, predecessori, Isildur).

## Personaggi ✅ (60)

| Nome | Categoria | Nascita | Morte |
|---|---|---|---|
| Celeborn | Elfi | -322 | aperta |
| Círdan | Elfi | -322 | aperta |
| Elrond | Elfi | -322 | aperta |
| Galadriel | Elfi | -322 | aperta |
| Gil-galad | Elfi | -322 | 0 |
| Legolas | Elfi | -322 | aperta |
| Sauron | L'Oscuro e i suoi servi | -322 | 3019 |
| Isildur | Númenóreani | -232 | 2 |
| Elladan | Elfi | 130 | aperta |
| Elrohir | Elfi | 130 | aperta |
| Arwen | Elfi | 241 | aperta |
| Gandalf | Maiar e Istari | 1000 | aperta |
| Radagast il Bruno | Maiar e Istari | 1000 | aperta |
| Saruman | Maiar e Istari | 1000 | 3019 |
| Re stregone di Angmar | L'Oscuro e i suoi servi | 1300 | 3019 |
| Eärnur | Uomini di Gondor | 1928 | 2050 |
| Smaug | L'Oscuro e i suoi servi | 2000 | 2941 |
| Gollum (Sméagol) | Hobbit | 2430 | 3019 |
| Thrór | Nani | 2542 | 2790 |
| Thráin II | Nani | 2644 | 2850 |
| Azog | L'Oscuro e i suoi servi | 2699 | 2799 |
| Thorin Scudodiquercia | Nani | 2746 | 2941 |
| Balin | Nani | 2763 | 2994 |
| Bifur | Nani | 2763 | aperta |
| Bofur | Nani | 2763 | aperta |
| Bombur | Nani | 2763 | aperta |
| Dori | Nani | 2763 | aperta |
| Nori | Nani | 2763 | aperta |
| Ori | Nani | 2763 | 2994 |
| Dáin Piediferro | Nani | 2767 | 3019 |
| Dwalin | Nani | 2772 | aperta |
| Óin | Nani | 2774 | 2994 |
| Glóin | Nani | 2783 | aperta |
| Bolg | L'Oscuro e i suoi servi | 2799 | 2941 |
| Arador | Dúnedain del Nord | 2820 | 2930 |
| Fíli | Nani | 2859 | 2941 |
| Kíli | Nani | 2864 | 2941 |
| Arathorn II | Dúnedain del Nord | 2873 | 2933 |
| Gimli | Nani | 2879 | aperta |
| Ecthelion II | Uomini di Gondor | 2886 | 2984 |
| Bilbo Baggins | Hobbit | 2890 | aperta |
| Thengel | Rohirrim | 2905 | 2980 |
| Gilraen | Dúnedain del Nord | 2907 | 3007 |
| Bard l'Arciere | Uomini di Dale | 2911 | 2977 |
| Gorbag | L'Oscuro e i suoi servi | 2919 | 3019 |
| Grishnákh | L'Oscuro e i suoi servi | 2919 | 3019 |
| Shagrat | L'Oscuro e i suoi servi | 2919 | 3019 |
| Uglúk | L'Oscuro e i suoi servi | 2919 | 3019 |
| Denethor II | Uomini di Gondor | 2930 | 3019 |
| Aragorn | Dúnedain del Nord | 2931 | aperta |
| Théoden | Rohirrim | 2948 | 3019 |
| Frodo Baggins | Hobbit | 2968 | aperta |
| Boromir | Uomini di Gondor | 2978 | 3019 |
| Théodred | Rohirrim | 2978 | 3019 |
| Samvise Gamgee | Hobbit | 2980 | aperta |
| Meriadoc Brandibuck (Merry) | Hobbit | 2982 | aperta |
| Faramir | Uomini di Gondor | 2983 | aperta |
| Peregrino Tuc (Pipino) | Hobbit | 2990 | aperta |
| Éomer | Rohirrim | 2991 | aperta |
| Éowyn | Rohirrim | 2995 | aperta |

## Esclusi

- **Beorn:** nascita «prima del 2941» e morte «prima del 3018», solo limiti.
- **Golfimbul** (morto nel 2747), **Déagol** (2463), **Halbarad** (3019): solo l'anno di morte, nessun inizio sensato.
- **Gothmog, Thranduil, Elendil, Anárion:** tolti su richiesta.
- **Mouth of Sauron, Glorfindel, Gríma, Barbalbero:** nessun anno verificato in questa passata.
- **Re di Gondor, Sovrintendenti, Dúnedain, re di Arnor e di Rohan oltre i predecessori diretti:** date raccolte (da Tolkien Gateway) ma non inserite, su richiesta.

## Gruppi

La Compagnia dell'Anello (compatto) · La spedizione a Erebor · Il Bianco Consiglio · Casa dei Sovrintendenti · Casa di Eorl (Rohan) · Dúnedain del Nord. Massimo 2 per personaggio.

## Fili

1. **I portatori dell'Anello** («elenco»): Isildur → Gollum → Bilbo → Frodo → Sam.
2. **La stirpe di Durin** («elenco», parte spento): Thrór → Thráin II → Thorin → Dáin.
3. **La spada di Isildur** («elenco»): Isildur → Arador → Arathorn II → Aragorn. I frammenti di Narsil passano agli eredi di Isildur; tra Isildur e Arador mancano più di trenta generazioni, i nomi sono una selezione.

## Eventi

| Anni | Evento |
|---|---|
| 0 | Isildur taglia l'Anello a Sauron |
| 2 | Isildur muore ai Campi Iridati |
| 1300–1975 | Regno di Angmar |
| 2460–2941 | Sauron a Dol Guldur (il Negromante) |
| 2463 | Sméagol trova l'Anello |
| 2770–2941 | Smaug a Erebor |
| 2799 | Battaglia di Azanulbizar |
| 2941 | Lo Hobbit |
| 2951 | Sauron si rivela |
| 3018 | Consiglio di Elrond |
| 3018–3019 | Guerra dell'Anello |
| 3021 | Fine della Terza Era |

## Dubbi e da fare

- **Il Bianco Consiglio** nasce nel 2463, ma l'evento non c'è. L'appartenenza di Radagast e di Círdan non è verificata, quindi non sono nel gruppo.
- **Bard:** la fonte dà solo la morte (2977); la nascita (2911) è un'ipotesi.
- **Smaug:** «presumibilmente nato nel terzo millennio della Terza Era» (Tolkien Gateway); la barra parte dal 2000, primo anno dell'intervallo: per allungarla servirebbe un'ipotesi.
- **Elessar:** Aragorn è «Capo dei Dúnedain» dal 2933 e Re dal 3019; qui resta in una sola categoria (Dúnedain del Nord).
- **Cronologia discussa:** la cattura di Gollum è nel 3017 in Appendice B, ma nel 3018 nei *Racconti incompiuti*. Qui non serve.
- **Layout:** blocchi per gruppo; la zona 2700–3020 è affollata e alcune etichette si sovrappongono.
- La preview PNG non è ancora stata generata (si fa dopo la revisione con Federico).
