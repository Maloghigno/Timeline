# Timeline v3: crea la tua timeline

La v2 che parte vuota: inserisci tu personaggi, gruppi, categorie, fili ed eventi, con anni tuoi (interi, anche negativi), per esempio per la cronologia di un libro fantasy.

- **Anni interi.** Barra dalla nascita alla morte; morte vuota = ancora in vita (barra con la freccia). Suffisso degli anni a piacere (es. «E.S.»).
- **Gruppi** assegnati a mano, massimo 2 per personaggio. **Fili** per i legami (dinastie, maestro e allievo…). **Eventi** come bande verticali.
- **Righe calcolate prima di disegnare**, con lo stesso motore della v2 (`layout.js`, deterministico).
- **Dati solo nel browser** (localStorage): per salvarli o spostarli usa **Esporta JSON** e **Importa JSON**.
- Il pulsante **Esempio** carica un piccolo regno inventato.

## Esempio: Westeros 🐉

Il pulsante **Demo Westeros** (o il link [`v3/?demo=westeros`](https://maloghigno.github.io/Timeline/v3/?demo=westeros)) carica la cronologia delle *Cronache del ghiaccio e del fuoco* di George R. R. Martin.

- Copre il periodo dalla Conquista di Aegon (anni AC; quelli prima sono negativi) alla Guerra dei Cinque Re.
- Ci sono 56 personaggi e 21 draghi, compresi quelli di *House of the Dragon* e del *Cavaliere dei Sette Regni*.
- La casata è il colore della barra: Targaryen in nero, Stark in grigio, Baratheon in oro, Lannister in cremisi, Velaryon in verde mare, Hightower in verde oliva, draghi in arancio fuoco.
- Ci sono 8 gruppi (i Neri e i Verdi della Danza dei Draghi, Dunk ed Egg, le ribellioni Blackfyre, i ribelli di Robert…) e 14 eventi.
- Il filo **La corona dei Sette Regni** segue i 20 re nell'ordine di successione (`"ordine": "elenco"`), non di nascita. Il filo **Il cavaliere e lo scudiero** unisce Dunk ed Egg.
- Le date vengono da [A Wiki of Ice and Fire](https://awoiaf.westeros.org). Dove la fonte dà un intervallo, la barra parte dal primo anno e la scheda lo dice. Dati, tranelli e draghi esclusi sono in [`../appunti/westeros.md`](../appunti/westeros.md).
- File: [`demo/westeros.json`](demo/westeros.json) e l'anteprima [`demo/westeros.png`](demo/westeros.png).
- Il pulsante legge il file via web: aprendo la pagina direttamente dal computer (`file://`) il browser lo blocca, e in quel caso si usa **Importa JSON**.

![Demo Westeros](demo/westeros.png)

## Esempio: il Signore degli Anelli 💍

Il pulsante **Demo Signore degli Anelli** (o il link [`v3/?demo=lotr`](https://maloghigno.github.io/Timeline/v3/?demo=lotr)) carica la Terza Era di J. R. R. Tolkien.

- Gli anni vanno da −322 a 3021. L'**anno 0** è la fine della Seconda Era (S.E. 3441, quando Isildur taglia l'Anello a Sauron): la Terza Era (T.E.) tiene i suoi anni (T.E. 1 = anno 1), gli anni della Seconda Era sono negativi (S.E. M = M − 3441) e le schede riportano la data originale.
- Ci sono 63 personaggi, colorati per popolo (10 categorie), 7 gruppi (la Compagnia dell'Anello, l'Ultima Alleanza, La spedizione a Erebor, il Bianco Consiglio…), 12 eventi e 5 fili (i portatori dell'Anello, la stirpe di Durin, da Isildur ad Aragorn, i re della Marca, la morte di Smaug).
- **Predecessori:** per ogni re famoso c'è solo il predecessore diretto (Thengel per Théoden, Arador per Arathorn II, Thráin II e Thrór per Thorin, Eärnur per Aragorn, Ecthelion II per Denethor II).
- **Fasce per livello:** le categorie hanno un campo facoltativo `livello` e la timeline si dispone in fasce orizzontali, dal livello più basso (in alto) al più alto. Qui Elfi e Maiar stanno in alto, poi l'Oscuro, gli Uomini, i Nani e in fondo gli Hobbit; Gandalf e Legolas, che appartengono alla Compagnia, hanno un livello proprio (campo `livello` anche sul personaggio) per stare vicino ai compagni. Senza il campo, il disegno resta quello di sempre.
- **Immortali:** la barra di Elfi e Maiar parte dal bordo sinistro (−322), perché sono nati prima; lo spiega la nota a piè di pagina. Chi vive oltre il 3021 ha la barra aperta. Frodo, Bilbo, Gandalf, Elrond e Galadriel salpano nel 3021: non muoiono, quindi la barra è aperta. Per gli orchi e per Bard, di cui non si conosce la nascita, vale una vita media supposta (100 anni gli orchi, 75 gli Uomini), dichiarata nella nota a piè di pagina.
- Le date vengono da [Tolkien Gateway](https://tolkiengateway.net) e dalle Appendici del libro. Scelte, fonti e personaggi esclusi sono in [`../appunti/signore-degli-anelli.md`](../appunti/signore-degli-anelli.md).
- File: [`demo/lotr.json`](demo/lotr.json).

## Formato del file JSON

```json
{
  "versione": 3,
  "titolo": "Il mio libro",
  "suffisso": "E.S.",
  "categorie": [{ "id": "c1", "nome": "Sovrani", "colore": "#8e3b46", "livello": 0 }],
  "gruppi":    [{ "id": "g1", "nome": "Casa dei Corvi", "colore": "#b4565c" }],
  "personaggi": [{ "id": "p1", "nome": "Aldric", "nascita": 1090, "morte": 1161,
                   "categoria": "c1", "gruppi": ["g1"], "descrizione": "…" }],
  "fili":      [{ "id": "f1", "nome": "La stirpe", "colore": "#b4565c", "membri": ["p1"], "ordine": "nascita" }],
  "eventi":    [{ "id": "e1", "nome": "La Guerra", "da": 1187, "a": 1194, "colore": "#6b4a3a" }]
}
```

I gruppi hanno un campo facoltativo `compatto: true`: chi sta in due gruppi, di cui uno solo compatto, viene posato nel blocco compatto (la demo lo usa per la Compagnia dell'Anello). `morte: null` = ancora in vita. `nota` (testo facoltativo, fino a 700 caratteri) compare a piè di pagina: serve a dichiarare le convenzioni sulle date e le fonti. `livello` (numero intero, facoltativo, sulla categoria o sul singolo personaggio) mette le categorie in fasce orizzontali: il più basso sta in alto. Per i fili, `ordine` vale `"nascita"` (i membri collegati per anno di nascita, predefinito) oppure `"elenco"` (nell'ordine di `membri`, per esempio una successione al trono). Gli id sono stringhe a scelta, uniche; i colori sono esadecimali `#rrggbb`.
In importazione i dati vengono controllati: un file non valido viene rifiutato con il motivo.
