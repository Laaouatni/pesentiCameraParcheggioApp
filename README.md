# pesentiCameraParcheggioApp
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/pesentiCameraParcheggioApp)

> ⚠️ this repo is part of a group of repo that connect together so use to have a better understanding of the system before seeing this repo: https://github.com/Laaouatni/pesentiSmartParkingSystem

Applicazione browser che usa la fotocamera dello smartphone per rilevare lo
stato di nove posti auto e degli avvisi ai due cancelli del sistema di
parcheggio Pesenti.

L'app acquisisce il video, disegna i frame su un elemento Canvas, sovrappone
una griglia 3×3 e confronta i colori dei pixel dentro i nove posti e i due
cancelli. I risultati vengono inviati al middleware WebSocket soltanto quando
sono cambiati rispetto al frame precedente.

Non usa librerie esterne di computer vision: l'elaborazione è implementata
direttamente in JavaScript con `getImageData()`, valori RGB, tolleranze cromatiche
e calcoli percentuali.

## Ruolo nel sistema

```mermaid
flowchart LR
    Phone["Fotocamera dello smartphone"] --> Video["Elemento video"]
    Video --> Canvas["Canvas 2D"]
    Canvas --> Detect["Analisi RGB dei 9 posti"]
    Canvas --> Gates["Analisi dei 2 cancelli"]
    Detect -->|"slotsCameraInput:0,1,..."| WS["Middleware WebSocket"]
    Gates -->|"cancelloCameraInput:0,1"| WS
    WS --> ESP["ESP32"]
    WS --> Remote["Telecomando web"]
    ESP --> LEDs["NeoPixel"]
    ESP --> Servos["Servomotori"]
```

Il repository contiene il sensore e l'interfaccia di configurazione, non il
firmware dei cancelli né il backend.

### Componenti correlati

- [Middleware WebSocket Node.js](https://github.com/Laaouatni/pesentiNodeJsWsMiddleware)
- [Client ESP32](https://github.com/Laaouatni/pesentiEsp32ClientParcheggio)
- [Telecomando web](https://github.com/Laaouatni/pesentiTelecomandoParcheggio)
- [Repository contenitore del sistema](https://github.com/Laaouatni/pesentiSmartParkingSystem)

## Tecnologie

- HTML5
- CSS3
- JavaScript ES Modules
- MediaDevices / `getUserMedia`
- elemento `<video>`
- Canvas 2D
- WebSocket
- Wake Lock API
- Fullscreen API
- Screen Orientation API

Non sono utilizzati framework, bundler, npm, D3, OpenCV o altre librerie di
computer vision nel sorgente attuale.

## Struttura del repository

```text
.
├── index.html
├── script.js
├── style.css
├── src/
│   ├── srcActivateCamera.js
│   ├── srcConfigCostants.js
│   ├── srcCreateCtx.js
│   ├── srcCreateWebSocketClient.js
│   ├── srcDomCostants.js
│   ├── srcDontTurnOffTheSite.js
│   ├── srcFullScreenBtn.js
│   ├── srcHexToRgb.js
│   ├── srcResizeVideoCanvas.js
│   ├── srcRgbToHex.js
│   ├── srcUpdateColorInputsDinamically.js
│   ├── srcUpdateTolleranzaInputsDinamicamente.js
│   ├── srcUpdateValueConfigInputs.js
│   ├── srcVideoLogic.js
│   ├── srcWebSocketSendingLogic.js
│   └── frameLogic/
│       ├── srcAnalyzeParkingSlot.js
│       ├── srcColorParkingItems.js
│       ├── srcFrameLogic.js
│       ├── srcGetThisParkingItemPositionData.js
│       └── srcShowFrameInUi.js
└── styles/
    ├── cancelliContainer.css
    ├── controlsElement.css
    ├── parkingViewElement.css
    └── sizeInputsContainer.css
```

Il punto di ingresso è `script.js`. Il resto della logica è separato in moduli
per fotocamera, DOM, configurazione, video, pixel, WebSocket e stile.

## Interfaccia

La pagina contiene due aree:

- la vista del parcheggio con `<video>`, `<canvas>` e gli elementi sovrapposti;
- il pannello di configurazione con controlli e slider.

La vista contiene:

- nove `.parkingItem` divisi in tre gruppi;
- due `.cancelloItem`;
- un canvas posizionato sopra o sotto gli elementi in base agli indici z;
- un gruppo sinistro in colonna inversa;
- un gruppo superiore in orizzontale;
- un gruppo destro in colonna.

I bordi dei posti vengono colorati in verde o rosso:

| Risultato | Colore CSS |
| --- | --- |
| Posto libero | Verde |
| Posto occupato | Rosso |
| Cancello libero | Verde |
| Cancello con avviso | Rosso |

Il codice assegna `--slotColor` a ciascun elemento, e CSS usa la variabile per
disegnare il bordo. Lo stato visivo è quindi ottenuto contemporaneamente
all'array inviato al WebSocket.

Su schermi con larghezza inferiore a 900 px il layout è verticale. Su schermi
più grandi la vista e il pannello vengono affiancati.

## Layout configurabile

Il modulo principale definisce `sizeConfig` con valori predefiniti per:

- ingrandimento della vista;
- spaziatura dei posti;
- larghezza e altezza dei posti;
- padding;
- spessore bordo;
- raggio degli angoli;
- dimensioni complessive della vista;
- distanza tra posti e cancelli;
- spaziatura dei cancelli;
- dimensioni dei cancelli;
- coordinate X/Y della vista.

Per ogni proprietà viene generato automaticamente un `<input type="range">`.
Il codice aggiorna variabili CSS come:

```text
--sizeConfig-parkingZoom
--sizeConfig-slotWidth
--sizeConfig-parkingViewWidth
```

Questi controlli permettono di adattare la griglia alle dimensioni della
fotocamera e alla disposizione reale del parcheggio.

### Configurazione dello schermo

Il pulsante `ruota schermo` prova a:

- entrare in fullscreen;
- bloccare l'orientamento in orizzontale;
- nascondere il pulsante finché la pagina resta in fullscreen.

L'orientamento usa:

```javascript
window.screen.orientation.lock("landscape")
```

Il risultato dipende dal browser e dal gesto dell'utente. Sul desktop o su
browser che non supportano l'orientamento, il fullscreen può comunque essere
confermato mentre la rotazione può fallire.

Il pulsante `nascondi` nasconde o mostra:

- controlli dei colori;
- slider delle dimensioni;
- slider della tolleranza.

## Fotocamera

`srcActivateCamera.js` chiede alla fotocamera:

- camera posteriore tramite `facingMode: "environment"`;
- rapporto d'aspetto esatto pari alle dimensioni correnti della vista;
- eventuale fallback con `getUserMedia({ video: true })`.

`getUserMedia()` viene richiamato dopo 100 ms e anche quando le dimensioni
vengono modificate dal pannello.

Il sorgente non deve essere aperto da `file://` in modalità affidabile: per
permettere `getUserMedia()` e i moduli ES, usare HTTPS o un server locale.

### Wake Lock

La funzione `srcDontTurnOffTheSite()` prova a mantenere lo schermo acceso:

```javascript
navigator.wakeLock.request("screen")
```

Se l'API non è disponibile o la richiesta fallisce, il codice usa `console`
oppure mostra un `alert`. Wake Lock non è disponibile in tutti i browser.

## Canvas e frame

Quando il video genera l'evento `playing`, l'app:

1. ridimensiona il canvas alle dimensioni della vista;
2. avvia un `setInterval` a 30 FPS;
3. disegna il frame corrente nel canvas;
4. analizza nove posti e due cancelli;
5. aggiorna i colori nella pagina;
6. invia i dati al middleware se sono cambiati.

Il canvas usa:

```javascript
canvasElement.getContext("2d", {
  alpha: false,
  willReadFrequently: true,
})
```

La lettura frequente viene dichiarata esplicitamente con
`willReadFrequently: true`, perché l'algoritmo usa `getImageData()`.

## Algoritmo di rilevamento

L'elaborazione è contenuta in `src/frameLogic/srcAnalyzeParkingSlot.js`.

Per ogni elemento vengono calcolati:

- coordinata X relativa alla vista;
- coordinata Y relativa alla vista;
- larghezza;
- altezza.

Poi il canvas estrae l'immagine con:

```javascript
ctx.getImageData(x, y, width, height)
```

### Pixel RGB

Ogni pixel viene letto come quattro valori:

```text
R, G, B, Alpha
```

Il codice ignora l'Alpha e esamina i primi tre.

Vengono calcolate:

- la differenza massima tra i canali RGB;
- il confronto con il nero configurabile;
- il confronto con il bianco configurabile;
- una tolleranza cromatica.

Un pixel viene ignorato se:

- i canali sono relativamente vicini tra loro, cioè un colore grigio;
- supera il riferimento bianco meno la tolleranza;
- resta sotto il riferimento nero più la tolleranza.

### Tolleranza

Il valore iniziale è `30`.

Il pannello permette di modificarlo da `5` a `50`.

Il filtro controlla:

- differenza tra R, G e B;
- vicinanza al nero;
- vicinanza al bianco.

Semplificando, colori neutri o molto vicini ai riferimenti vengono ignorati,
mentre colori chiaramente diversi vengono considerati pixel rilevati.

### Riferimenti nero e bianco

I valori iniziali sono:

```text
Nero:  [0, 0, 0]
Bianco:[255, 255, 255]
```

Gli `<input type="color">` permettono di cambiare i valori durante l'uso.
Il colore scelto viene convertito da esadecimale a array RGB e poi salvato nei
moduli di configurazione.

Questa calibrazione serve ad adattare il rilevamento alle luci ambientali
del parcheggio reale.

### Rapporto dei pixel colorati

Il limite iniziale è `8%` del totale dei pixel letti nell'area.

Il codice calcola:

```javascript
const minColoredPixelsNeeded = totalPixels * 0.08;
```

Quando vengono trovati abbastanza pixel, l'elemento viene marcato come
occupato. In caso contrario viene considerato libero.

Nel ciclo attuale la variabile `isOccupied` viene aggiornata prima
dell'incremento finale del contatore. L'algoritmo va quindi considerato
approssimativo e testato sull'hardware reale prima di modificarne la soglia:
il risultato dipende fortemente da luce, cornici, zoom e posizione dei rettangoli.

## Aggiornamento dei nove posti

I nove `.parkingItem` vengono letti nell'ordine DOM:

1. gruppo sinistro;
2. gruppo superiore;
3. gruppo destro.

Per ogni elemento l'app:

1. legge il frame;
2. esegue l'analisi;
3. assegna `red` se occupato;
4. assegna `green` se libero;
5. aggiunge `1` o `0` nell'array dei posti.

L'array viene inviato come:

```text
slotsCameraInput:0,1,0,0,1,0,0,1,0
```

Ogni posizione corrisponde a un `.parkingItem` nell'ordine in cui viene
attraversato il DOM.

## Aggiornamento dei cancelli

I due `.cancelloItem` vengono analizzati nello stesso modo dei posti.

Il primo elemento rappresenta l'ingresso e il secondo l'uscita.

Il payload inviato è:

```text
cancelloCameraInput:0,1
```

- il primo valore rappresenta l'ingresso;
- il secondo rappresenta l'uscita;
- `1` indica un risultato di occupazione/avviso;
- `0` indica nessun avviso.

I posti e i cancelli sono rilevati nella stessa iterazione, ma formano due
payload distinti.

## Invio WebSocket

La connessione usa:

```javascript
wss://pesentiws-43f6274c0f11.herokuapp.com/
```

Ogni 30 FPS il modulo tenta di inviare:

- `slotsCameraInput`;
- `cancelloCameraInput`.

Il codice invia soltanto se il payload è diverso dal precedente.

Questo evita di reinviare lo stesso stato a ogni frame. Per un nuovo stato:

```javascript
ws.send(thisString)
```

viene chiamato una sola volta finché il payload non cambia di nuovo.

Se il WebSocket non è aperto:

```javascript
readyState === WebSocket.OPEN
```

l'invio viene saltato.

Alla chiusura della connessione la pagina ricarica l'intera app.

## Pipeline a ogni frame

Il percorso completo è:

```text
videoElement
  -> drawImage() su Canvas
  -> ridimensionamento/posizionamento degli elementi
  -> getImageData() per ogni posto
  -> confronto RGB/grigio/nero/bianco
  -> array 0/1 dei posti
  -> array 0/1 dei cancelli
  -> confronto con l'invio precedente
  -> WebSocket
  -> middleware
  -> ESP32 e telecomando
```

Il modulo `srcFrameLogic.js` riporta il frame da zero ad ogni iterazione,
impostando prima due array vuoti e poi riempiendoli in `srcColorParkingItems.js`.

## Avvio locale

Il repository non contiene npm, package.json o un processo di build.

Aprire il progetto con un server HTTP statico è necessario per:

- caricare correttamente i moduli ES;
- usare `getUserMedia()` con condizioni coerenti;
- usare HTTPS o `localhost`.

### Visual Studio Code

Aprire la cartella del repository e avviare Live Server o un altro server
statico sull'origine locale. È possibile usare:

```bash
python3 -m http.server 5501
```

Aprire:

```text
http://localhost:5501/
```

Poi consentire l'accesso alla fotocamera quando il browser lo richiede.

Su telefoni reali bisogna eseguire il sito da una rete HTTPS o da una procedura
locale supportata dal browser. `getUserMedia()` non è garantito su semplici
server HTTP remoti.

## Uso

1. Avviare la pagina dal telefono o dal browser del dispositivo scelto.
2. Consentire l'accesso alla fotocamera.
3. Posizionare la fotocamera sopra il parcheggio fisico.
4. Usare il pulsante `ruota schermo` per fullscreen e orientamento orizzontale.
5. Allineare i nove rettangoli con i nove posti.
6. Impostare nero e bianco per l'ambiente reale.
7. Regolare la tolleranza cromatica.
8. Usare gli slider delle dimensioni per adattare la griglia.
9. Verificare che i bordi siano verdi o rossi secondo lo stato reale.
10. Mantenere lo schermo acceso mentre l'app è attiva.

Il pannello può essere nascosto dopo la configurazione per lasciare più spazio
alla vista.

## Parametri principali

Configurazione dei frame e rilevamento:

| Parametro | Valore iniziale | File |
| --- | ---: | --- |
| FPS | 30 | `srcConfigCostants.js` |
| Rapporto minimo pixel colorati | 8% | `srcConfigCostants.js` |
| Delta tolleranza | 30 | `srcConfigCostants.js` |
| Nero | `[0, 0, 0]` | `srcConfigCostants.js` |
| Bianco | `[255, 255, 255]` | `srcConfigCostants.js` |

Il pannello modifica tolleranza e riferimenti nero/bianco in tempo reale.
Le dimensioni dei rettangoli sono anch'esse modificabili tramite slider.

## Limiti attuali

- Il dominio WebSocket è scritto direttamente nel codice.
- Non esiste fallback persistente per la riconnessione.
- Alla chiusura del WebSocket la pagina viene ricaricata.
- `getUserMedia()` può essere chiamato più volte durante modifiche e resize.
- Un nuovo stream non viene sempre fermato prima di sostituirlo.
- L'app non chiude il vecchio `MediaStreamTrack`.
- Il canvas ridimensiona la vista, ma il video viene distorto in
  `drawImage(videoElement, 0, 0, canvasWidth, canvasHeight)`.
- Non viene mantenuto l'aspect ratio originale del video nel canvas.
- L'elaborazione legge tutti i pixel di nove posti e due cancelli a 30 FPS.
- Il target di 30 FPS può essere oneroso su telefoni economici.
- Non viene misurato il tempo effettivo di elaborazione.
- `setInterval` continua a programmare anche quando il tab perde attenzione.
- Non viene controllato il tempo reale tra l'esecuzione dei frame.
- L'algoritmo distingue tra grigio, bianco e nero, ma non identifica oggetti
  specifici.
- Ogni colore non neutro può contribuire al rilevamento.
- Il rapporto dei pixel colorati non distingue forma, posizione o tipo di
  ostacolo.
- Il rilevamento dipende da ombre, riflessi, texture e cambiamenti di luce.
- Il canvas analizza rettangoli sovrapposti a una vista in tempo reale.
- Le aree vengono ridefinite visivamente da CSS e slider.
- Il software non salva una calibrazione tra reload o sessioni.
- Non usa modelli di computer vision.
- Non esegue tracciamento degli oggetti.
- Non distingue macchinina, persona o altro ostacolo con colore diverso.
- Non conserva una storia degli stati rilevati.
- Non verifica per quanti frame consecutivi esiste un cambiamento.
- I due cancelli usano lo stesso algoritmo dei posti.
- Il primo elemento cancelli è ingresso, il secondo è uscita.
- Non sono presenti test automatici.
- Non è presente un manifest PWA o un service worker.
- Le API fullscreen, orientamento e Wake Lock richiedono browser compatibili.
- Il pulsante `ruota schermo` ignora gli errori restituiti da
  `requestFullscreen()` o `screen.orientation.lock()`.
- La pagina può richiedere il permesso della fotocamera più volte.

## Procedura di calibrazione consigliata

1. Mettere il parcheggio nella posizione reale.
2. Impostare tutti i posti come vuoti.
3. Osservare il colore rilevato in condizioni normali.
4. Regolare il nero e il bianco in modo da ignorare il pavimento.
5. Modificare la tolleranza fino a separare il colore dell'oggetto dal colore
   del fondo.
6. Posizionare una macchinina in ogni posto.
7. Verificare i nove bordi uno alla volta.
8. Ripetere la prova con illuminazione diversa.
9. Modificare lentamente la soglia percentuale o i rettangoli se necessario.

Il valore corretto dipende dal filmato reale; non esiste una singola soglia
universale per tutte le camere e tutte le luci.

## Considerazioni storiche

La repository contiene 107 commit. La cronologia è concentrata principalmente
tra aprile e maggio 2025, con un ultimo aggiornamento del 8 settembre 2025.

I messaggi mostrano l'evoluzione tecnica:

- primo esperimento con fotocamera e frame;
- test con `MediaStreamTrackProcessor`;
- test isolati per stabilire se i rallentamenti fossero legati al mobile;
- riscrittura dell'elaborazione;
- passaggio a `video` e `canvas`;
- modularizzazione dei file;
- ottimizzazione della versione successiva;
- aggiunta di dimensioni configurabili;
- aggiunta di colori, tolleranza e Wake Lock;
- correzione di bug nei moduli.

Commit come `save`, `test` o `Update script.js` sono checkpoint di sviluppo,
non release verificate. La README descrive il codice attuale, non l'intera
sequenza delle esperienze fallite.

## Documentazione del progetto

Il progetto completo include anche firmware, telecomando e middleware:

- [Documento di progetto e diario dello sviluppo](https://docs.google.com/document/d/1FFdVeKuMIhmwBgXV3jw8s4W6VjJ6XbyIKw_SbB01VEA/edit?usp=drivesdk)
- [Video dimostrativo](https://drive.google.com/file/d/1PUMeuo5cah0uh3Rg1nmGI6J3yx-ZBISG/view?usp=drivesdk#t=240)
- [Cartella con video e materiali](https://drive.google.com/drive/folders/1ncvyAmWnHh66GQ1X4D6j5L6-yxsa5lMu)
