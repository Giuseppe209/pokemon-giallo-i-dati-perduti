# Guida agli emulatori – I DATI PERDUTI

Come avviare il gioco e quali impostazioni usare, emulatore per emulatore.
Ti serve il gioco già pronto, cioè la tua ROM con la patch applicata: vedi le [Istruzioni passo per passo](ISTRUZIONI.md).

## Quale scelgo?

| Dove giochi | Consigliato | In alternativa |
|---|---|---|
| **PC** (Windows, Mac, Linux) | [SameBoy](#sameboy-pc) | [mGBA](#mgba-pc), [VisualBoyAdvance-M](#visualboyadvance-m-pc) |
| **Android** | [RetroArch con Gambatte](#retroarch-android-iphone-pc) | [Lemuroid](#lemuroid-android), [Nostalgia.GBC](#nostalgiagbc-android) |
| **iPhone e iPad** | [SameBoy](#sameboy-iphone-e-ipad) | [RetroArch](#retroarch-android-iphone-pc), [Delta](#delta-iphone-e-ipad) |
| **Game Boy Advance, SP e Micro** (con cartuccia a scheda SD) | [Goomba Color](#goomba-color-game-boy-advance-sp-e-micro) | – |

Le prove sono state fatte su computer. Per i telefoni sono stati provati i motori delle app (Gambatte, mGBA, SameBoy), non le app su un telefono vero.
I nomi dei menu possono cambiare un po' da una versione all'altra.

---

## Vale per tutti

1. **Modello:** automatico o Game Boy Color. Mai "Game Boy" o "Super Game Boy".
2. **Mescolanza dei fotogrammi** (*Frame Blending* o *Interframe Blending*): **spenta**. Se è accesa, chi si muove lascia una scia sfocata.
3. **Orologio:** quello del telefono o del computer. Al primo avvio il gioco ti chiede di regolare l'ora.
4. **Salva dal menu START del gioco**, sempre. Gli stati rapidi dell'emulatore sono comodi, ma non devono essere il tuo unico salvataggio.
5. **Se esce una versione nuova della mod**, salva dal menu START, cambia il file del gioco e riparti da CONTINUA. Non caricare stati rapidi fatti con la versione vecchia.
6. **Vuoi il movimento dell'originale?** Nel gioco: OPZIONI → GRAFICA → FLUIDITÀ su NO.

---

## PC

### SameBoy (PC)
Sito: [sameboy.github.io](https://sameboy.github.io)

**Avvio:** apri SameBoy e trascina il file `.gbc` nella finestra.

**Impostazioni** (per Windows e Linux): premi **Esc**, poi **Options**.

| Menu | Voce | Valore |
|---|---|---|
| Graphic Options | **Frame Blending** | **Disabled** (di serie è *Accurate*: è lui che sfoca il movimento) |
| Graphic Options | Scaling Mode | Retain Integer Factor, per pixel tutti uguali |
| Graphic Options | Scaling Filter | Nearest Neighbor, per un'immagine nitida |
| Graphic Options | **Color Correction** | **Modern - Boost Contrast**, per colori più vivi |
| Emulation Options | Emulated Model | Pick Automatically, oppure Game Boy Color |
| Emulation Options | Real Time Clock | **Sync to System Clock** |

**Tasti di serie:** frecce per muoversi, **X** = A, **Z** = B, **Invio** = START, **Backspace** = SELECT. Si cambiano in *Control Options*.

Su Mac le stesse voci sono nelle impostazioni dell'app, con una disposizione diversa: [guida per Mac](https://giuseppe209.github.io/pokemon-giallo-i-dati-perduti/guida/#imp-mac).

### mGBA (PC)
Sito: [mgba.io](https://mgba.io)

**Avvio:** apri mGBA e carica il file `.gbc` dal menu **File**.

**Impostazioni:** *Strumenti → Impostazioni* (*Tools → Settings*).

- **Miscelazione dei frame** (*Interframe blending*): **spenta**.
- **Blocca rapporti aspetto** (*Lock aspect ratio*): accesa, così l'immagine non si deforma.
- **Forza ridimensionamento a interi** (*Force integer scaling*): accesa, per pixel tutti uguali.

L'orologio funziona senza regolare niente.

### VisualBoyAdvance-M (PC)
Sito: [visualboyadvance-m.org](https://visualboyadvance-m.org)

**Avvio:** menu **File**, poi *Open Game Boy Color*, e scegli il file `.gbc`.

Vanno bene le impostazioni di serie. Se il movimento lascia una scia, spegni *Interframe Blending* nelle opzioni video.
Dopo circa 500 giorni il gioco può chiederti di regolare di nuovo l'ora: è normale.

---

## Android e iPhone

### RetroArch (Android, iPhone, PC)
Sito: [retroarch.com](https://www.retroarch.com)

**Avvio:**
1. Copia il file `.gbc` sul telefono.
2. Apri RetroArch: **Carica core** (*Load Core*) → **Scarica un core** (*Download a Core*).
3. Scegli **Nintendo - Game Boy / Color (Gambatte)**. Se il telefono non propone il download, i core sono già nell'app.
4. Torna indietro, scegli *Load Content* e apri il file `.gbc`.

Vanno bene anche i core **mGBA** e **SameBoy**.

**Impostazioni:** a gioco aperto, *Quick Menu → Core Options*.

| Core | Voce | Valore |
|---|---|---|
| Gambatte | Emulated Hardware | Auto, oppure GBC |
| Gambatte, mGBA | Interframe Blending | spento |
| SameBoy | Real Time Clock Emulation | quello del dispositivo (*Sync to System Clock*) |

**Core da evitare:**
- **Gearboy:** l'orologio si ferma quando chiudi l'app.
- **TGB Dual:** l'orologio si perde a ogni chiusura e il gioco ti richiede l'ora ogni volta.

### Lemuroid (Android)
È il più semplice: scegli la cartella dove hai messo il file `.gbc` e il gioco compare nell'elenco.

**Impostazione importante:** lascia acceso **Autosave state** (salvataggio automatico dello stato). In italiano si chiama *Salvataggio automatico stato*. Se lo spegni, l'orologio si perde a ogni chiusura.

**Immagine nitida:** nelle impostazioni dell'app (ingranaggio), non nel menu del gioco, metti *Filtro schermo* su **Nitido**.

**Movimento a scatti:** se il telefono ha lo schermo a 90, 120 o 144 Hz, mettilo a **60 Hz** nelle impostazioni del telefono.

**Tutte le impostazioni, una per una:** [guida per Android](https://giuseppe209.github.io/pokemon-giallo-i-dati-perduti/guida/#imp-android).
Esci dal gioco usando il menu di Lemuroid, non chiudendo l'app di colpo.

### Nostalgia.GBC (Android)
Dal [Play Store](https://play.google.com/store/apps/details?id=com.nostalgiaemulators.gbclite). È un'app in più: se parti da zero, meglio Lemuroid.

**Cosa è stato provato:** il gioco sul motore di [NostalgiaLite](https://github.com/huzongyao/NostalgiaLite), un progetto derivato da Nostalgia, non sull'app vera. Grafica, salvataggio e orologio sono risultati a posto. I nomi qui sotto vengono da quel progetto: nell'app possono cambiare un po' o mancare.

**Impostazioni:** *Preferences → General Preferences*.

| Voce | Valore |
|---|---|
| **Emulation Quality** | **High**. Con Low e Medium lo schermo si aggiorna meno spesso e il movimento può andare a scatti. Se con High il gioco rallenta, usa Medium |
| **Load Battery Saves**, **Save Battery Saves** | **accesi**: sono i salvataggi del gioco |
| Quick Save/Load (solo versione Pro) | spento: un doppio tocco per sbaglio può caricare uno stato vecchio |
| Allow Rewinding | spento: può rallentare il gioco |
| Enable FF Button | spento; non usare l'avanti veloce mentre il gioco chiede l'ora |
| Turbo Buttons, Mute Sound | spenti |
| Force Fullscreen | acceso |
| Orientation, Vibrations | a piacere |
| Opacity (solo versione Pro) | a piacere |

**Colori:** sono un po' più spenti che negli altri emulatori. Dipende da Nostalgia, non dal gioco. Per averli un po' più vivi, nelle impostazioni dello schermo del telefono scegli la modalità colore *Vivace* o *Satura*, se c'è. Se non basta, usa Lemuroid.

**Salvataggio:** salva dal menu START, esci dal gioco e solo dopo chiudi l'app.
Se importi solo il file `.sav` da un altro emulatore, controlla l'ora in OPZIONI → OROLOGIO.

### SameBoy (iPhone e iPad)
Dall'[App Store](https://apps.apple.com/it/app/sameboy/id6496971295).

**Avvio:** salva il file `.gbc` nell'app File, poi aprilo o importalo con SameBoy.

**Impostazioni:**
- **Video → Frame Blending: Disabled**
- **Video → Color Correction: Modern – Boost contrast**, per colori più vivi
- **Audio → Enable Audio: Always**, così senti la musica anche con l'iPhone in silenzioso
- **Emulation → Real Time Clock Emulation: Sync to System Clock**

**Tutte le impostazioni, una per una:** [guida per iPhone e iPad](https://giuseppe209.github.io/pokemon-giallo-i-dati-perduti/guida/#imp-iphone).

### Delta (iPhone e iPad)
Dall'App Store. Importa il file `.gbc` con il pulsante **+**.
Non è stato provato con la mod: fai il [controllo dell'orologio](#il-mio-emulatore-non-è-in-elenco).

---

## Game Boy Advance, SP e Micro

### Goomba Color (Game Boy Advance, SP e Micro)
Sito: [dwedit.org](https://www.dwedit.org/gba/goombacolor.php)

È l'emulatore che molte cartucce con scheda SD usano per i giochi Game Boy Color. Usa la versione **2019** o una più nuova: la vecchia *alpha 6*, presente su alcune cartucce, ha gli stati salvati disattivati e una grafica incompleta.

**⚠️ Per salvare:** fai **SALVA** dal menu START, poi premi **L+R** per aprire il menu di Goomba, esci con **B** e solo dopo spegni. Senza L+R il salvataggio si perde.
Provalo subito a inizio partita: alla riaccensione deve comparire CONTINUA.

**Orologio:** Goomba non lo gestisce, quindi si gioca senza. Serve la mod **1.0.3** o più nuova: con le versioni prima, la schermata dell'ora resta ferma per più di 4 minuti.

**Cosa è stato provato:** Goomba Color dentro un emulatore, non su una console vera.

---

## Il mio emulatore non è in elenco

Puoi provarlo. Per sapere se l'orologio va bene:

1. regola l'ora nel gioco e salva dal menu START;
2. chiudi del tutto l'app;
3. aspetta 5 minuti e riapri con CONTINUA.

Se l'ora è andata avanti di 5 minuti e il gioco non ti chiede di regolarla, va bene.

---

## Problemi comuni

**Compare l'avviso che il gioco è solo per Game Boy Color.**
Il modello è sbagliato: mettilo su automatico o su Game Boy Color e riavvia il gioco.

**I personaggi sono sfocati o doppi quando si muovono.**
Spegni *Frame Blending* o *Interframe Blending*.

**I pixel sembrano di grandezze diverse.**
Attiva il ridimensionamento a numeri interi (*Integer scaling* o *Retain Integer Factor*).

**Il gioco chiede l'ora a ogni avvio.**
L'emulatore non salva l'orologio: usane uno consigliato. Con Lemuroid controlla *Autosave state*.

**È sempre pomeriggio.**
Controlla OPZIONI → OROLOGIO → GIORNO/NOTTE. Se è acceso, il tuo emulatore non ha l'orologio.

**Ho cambiato versione e il gioco si blocca.**
Hai caricato uno stato rapido vecchio. Riavvia il gioco e scegli CONTINUA.

**Ho cambiato il nome del gioco e non trovo più il salvataggio.**
Il salvataggio deve avere lo stesso nome del gioco: `I DATI PERDUTI.gbc` e `I DATI PERDUTI.sav` (in RetroArch `.srm`).
