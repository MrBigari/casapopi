# Casa nostra: il countdown dei Popi

Sito personale di Riccardo ("Popo") e della sua fidanzata ("Popa"), insieme "i Popi". Conta alla rovescia i giorni, le ore e i secondi fino a quando vanno a vivere insieme (**1 aprile 2027, ore 20:00**). Deve essere caldo, curato e "loro": ogni dettaglio è pensato per far sorridere Popa.

Si parla in italiano, anche nei commenti e nei messaggi di commit.

## Regole di base

- **Tutto vive in un solo file: `index.html`** (HTML + CSS + JS + SVG inline, nessuna dipendenza né build). Gli altri file (`manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png`) non si toccano se non richiesto.
- Pubblicato con **GitHub Pages** dal ramo `main` (repo `MrBigari/casapopi`): un push su `main` è la pubblicazione, dopo uno o due minuti.
- Riccardo modifica a mano anche lui il file nel repo: **fai sempre `git pull` prima di cominciare** e unisci le modifiche, non sovrascrivere mai con una copia vecchia.
- Prima di costruire qualcosa di grosso, di' in una riga cosa farai. A fine lavoro: cosa è cambiato, come vederlo in anteprima, cosa non hai potuto verificare (animazioni su telefono vero, suoni).

## Come è fatto `index.html`

1. **CSS** in testa. Le variabili dei colori (`--paper`, `--ink`, `--brass`, ...) hanno versione chiara e scura (`prefers-color-scheme`); le scene si adattano da sole.
2. **HTML**: l'illustrazione è un grande `<svg viewBox="0 0 480 400" class="door-svg">` (una casetta con la porta che si apre col passare del tempo), seguita da titolo, giorni, orologio, tappe, striscia "La nostra casa si riempie", pannello nascosto "Rivedi una scena".
3. **`<script>`**: in cima il blocco `CONFIG`, poi il resto del codice. `init()` in fondo avvia tutto; `refresh()` gira ogni 60 secondi; `initSeason()` ricalcola stagione, feste e decorazioni a ogni cambio di giorno.

### CONFIG (in cima al `<script>`)

Qui Riccardo cambia i contenuti senza toccare il codice: `target` e `start`, `names`, `place` (Roma), `weather`, `sound`, `seasonStart`, `birthdays`, `anniversaries` (anche `"**-16"` = ogni 16 del mese), `holidays`, `steps` (le tappe, con date e `done`), `replay` (scene da rivedere), `milestones` e `milestoneMessages` (palloncini col numero dei giorni), `trip` (weekend a Londra), `items` (gli oggetti comprati per casa: `have: true` quando c'è, `soon: "…"` se è in arrivo) e i testi dell'arrivo (`arrived*`).

### Livelli dell'SVG (dal basso verso l'alto)

scenografia (cielo, colline, alberi, casa, decorazioni `deco-*` del prato) → `#lit` (cose che restano illuminate anche di notte: luci, ghirlande, personaggi, cuoricini) → `#flyers` (cose che volano: Babbo Natale, Befana, aereo) → `#hits` (le zone da toccare, trasparenti, **in cima a tutto**; nel livello `#hits` vince l'ultimo elemento nel DOM dove due zone si sovrappongono).

## Feste e decorazioni: come funziona

- Ogni festa in `CONFIG.holidays` ha un nome, un intervallo (`from`/`to`, anche relativo alla Pasqua: `"pasqua-7"`, `"pasqua+1"`), una `emoji` e, se serve, un `message` (la frase sotto il titolo) e `year` per feste di un anno solo.
- Quando la festa è attiva il `<body>` riceve **una classe con lo stesso nome della festa** (es. `body.natale`).
- Le decorazioni sono gruppi SVG con classe `deco deco-<nome>`: nascosti di default, `body.<nome> .deco-<nome> { display: block }`. Un gruppo può avere più classi `deco-*` (la coppia dei Popi compare in più feste).
- Il **compleanno** (`body.compleanno`) ha la precedenza: nasconde le altre feste (c'è una regola CSS che elenca i `deco-*` da nascondere: aggiornala quando aggiungi una festa).
- La frase sotto il titolo si compone in `initSeason()`: ricorrenze, messaggi delle feste (anche per giorno, `dayMessages` per la Pasqua), traguardo.

Feste e scene oggi nel sito: stagioni e meteo reale (Open-Meteo), giorno/notte, Halloween, Natale (albero grande toccabile, regali, Babbo Natale), Capodanno (fuochi d'artificio), Befana, San Valentino, Carnevale, Pasqua (coniglietto, caccia alle 5 uova, pulcino, ghirlanda; Pasquetta col picnic), 25 aprile, 1 maggio, 8 marzo (mimosa), mesiversario ogni 16, compleanni, il weekend a Londra 29-31 gennaio 2027 (aereo agli orari veri, Popa che aspetta), i traguardi dei giorni che mancano, e la scena finale dell'arrivo.

## Trappole già incontrate

- **Una classe CSS usata per un elemento che si muove non deve avere lo stesso nome di una classe del `<body>`**: `.befana` animava tutta la pagina. Gli elementi in volo usano nomi diversi (`.befana-volo`, `.plane-volo`, `.bunny-run`).
- **Un'animazione CSS su `transform` sostituisce l'attributo `transform` dello stesso elemento.** Per animare e posizionare, annida due gruppi: quello esterno con `transform="translate(...)"`, quello interno con la classe animata (l'origine dell'animazione è l'origine locale).
- `renderHome()` (striscia degli oggetti) va chiamata solo in `init()`, non nel `refresh()` ogni minuto.
- Quando sposti o tagli blocchi SVG, controlla che i `<g>` aperti e chiusi siano in numero uguale e rigenera l'immagine per vedere che non si sia rotta.
- Le date di Roma si prendono con `romeToday()` / `zoned(date, tz)`, mai con `new Date()` diretto: le anteprime (`?data=`, `?ora=`) passano da lì.
- Il meteo reale (Open-Meteo) non risponde dall'ambiente di sviluppo di Claude: nei test usa `?meteo=` o intercetta la richiesta.

## Anteprime (parametri nell'indirizzo)

| Parametro | Cosa fa |
|---|---|
| `?data=2027-03-08` | simula quel giorno (anche per feste, traguardi, Londra, Pasqua) |
| `?ora=19:35` | simula l'ora di Roma (giorno/notte, orari dei voli) |
| `?stagione=inverno` | forza la stagione |
| `?festa=natale` | forza una festa (`?festa=nessuna` per toglierle tutte) |
| `?meteo=pioggia` | forza il meteo (`sereno`, `nuvoloso`, `pioggerella`, `pioggia`, `temporale`, `neve`, `nebbia`, `vento`, `freddo`, `gelo`, `arcobaleno`) |
| `?compleanno=Popo` | forza il compleanno di chi indichi |
| `?ricorrenza=1` | forza la ricorrenza n. 1 (il mesiversario) |
| `?traguardo=30` | forza il traguardo dei 30 giorni |
| `?viaggio=via` | forza la fase del weekend a Londra (`prima`, `via`, `dopo`) |
| `?rivedi=1` | apre il pannello delle scene passate (`?rivedi=tutte` mostra anche le future) |

Il pannello **"Rivedi una scena"** si apre anche con **cinque tocchi veloci sul titolo** ("Popo & Popa · stagione") e mostra solo le scene già passate, così Popa non si rovina le sorprese. Quando si rivede una giornata compare in basso una pillola "Torna a oggi".

## Come si prova (senza un telefono)

Playwright con Chromium: apri `file:///…/index.html?data=…&ora=…&meteo=sereno`, intercetta `**/api.open-meteo.com/**` (`route.abort()` o una risposta finta), e fai uno screenshot dell'elemento `svg[viewBox="0 0 480 400"]`. Per i test d'insieme controlla le classi del `<body>` e la frase (`#anniversary`) in tutte le date delle feste e verifica che non ci siano errori in pagina (`page.on('pageerror')`). Per le animazioni in CSS si possono fermare a un istante (`element.getAnimations()[0].pause(); currentTime = …`).

## Git

```
git pull origin main
git -c user.name="Claude" -c user.email="noreply@anthropic.com" commit -qam "Messaggio in italiano"
git push origin main
```

I messaggi di commit finiscono con le righe di attribuzione richieste dalla sessione.

## Idee ancora aperte

- Aggiornare `items` (`have: true`) quando arriva il letto e aggiungere altri acquisti.
- Santa Lucia (13 dicembre) non è stata fatta.
- Il giorno dell'arrivo (1 aprile) potrebbe avere qualcosa di speciale nelle ore prima delle 20:00.
