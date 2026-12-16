# VDV_LIGHT PRO

**Regia per spettacoli teatrali su macOS e Windows.** Gestisce cue, audio, video, immagini, testi e luci DMX da un'unica interfaccia. Importa i progetti QLab 5.

<!-- CHANGELOG_START -->
## Cosa c'è di nuovo in v0.4.8

VDV_LIGHT PRO — novità della versione 0.4.8
Autore: Matteo Tibiletti

Pagina download — versione 0.4.8
Questa versione porta «SPEGNI IMPIANTO», il menu degli ultimi cinque show, i file .cueshow che si aprono con doppio clic e, per la prima volta, la versione per LINUX. Qui trovi anche le novità delle versioni precedenti (0.4.7, 0.4.6, 0.4.5, 0.4.3.1, 0.4.3 e 0.4.2). Gli show e le impostazioni delle versioni 0.4.x si aprono senza problemi.

Novità della 0.4.8

Spegni impianto (pulsante rosso «⏻ Spegni impianto» in fondo al dashboard, o menu Luci)
- Ferma Party time e tutti i cue, rilascia il mixer, poi spegne ogni canale di ogni faro, uno alla volta (circa 6 secondi), e tiene a zero tutti i 512 canali di ogni uscita per altri 3 secondi. Una finestra mostra l'avanzamento e dice quando l'impianto è davvero spento.
- «Spegni tutte le luci» ora ferma anche Party time (prima lo lasciava riaccendere i fari) e rilascia i valori a mano del mixer.
- Quando chiudi il programma, per un istante invia solo zeri: i fari non restano sull'ultimo quadro.

Schermata di apertura
- «Riapri l'ultimo» ha il menu «▾ Ultimi 5» con gli ultimi cinque show aperti: scegli quello che ti serve senza cercarlo nel Finder.

File .cueshow
- Hanno l'icona di VDV_LIGHT PRO e un doppio clic li apre nel programma (Mac e Linux; su Windows anche trascinandoli sull'icona).

Linux
- Nuova distribuzione per Linux a 64 bit (.tar.gz) con installazione per l'utente (menu delle applicazioni, icona, apertura dei .cueshow).

Novità della 0.4.7

Party time (pulsante «🎉 Party time» in alto, o menu Luci)
- I fari del patch, quelli del dashboard, vanno da soli: colori che si alternano (palette Neon, Arcobaleno, Colori VDV, Caldi, Freddi), teste mobili che si muovono a caso, intensità che pulsano a tempo, gobo a caso e, a richiesta, strobo (spento di base, con avviso). Non serve nessuno in consolle.
- Tempo: «Automatico» (cursore da 60 a 200 battiti al minuto, oppure TAP) o «A tempo di musica»: il programma ascolta il microfono o l'ingresso audio del Mac e segue la cassa. Si vede il livello, una luce che lampeggia a ogni battito e il tempo riconosciuto.
- Microfono: il pulsante «Consenti e prova il microfono» fa comparire la richiesta del Mac e mostra il livello; se il programma non è nell'elenco Privacy e sicurezza › Microfono c'è «Ripristina la richiesta» (poi bisogna chiudere e riaprire il programma, come dice il messaggio che compare, con un pulsante per chiuderlo), e un altro pulsante apre direttamente quella pagina delle impostazioni.
- Zoom: per i fari e le teste mobili con lo zoom, «Zoom dei fari» ne imposta l'apertura (da 0 a 100 %) e, se vuoi, lo fa aprire e chiudere a tempo di musica, con l'ampiezza che scegli.
- Si scelgono i fari coinvolti e la luminosità massima. Esc ferma tutto e i fari tornano a riposo. Gli schemi cambiano a caso senza ripetersi subito.

Novità della 0.4.6

Copia e incolla dei cue
- Ctrl+C e Ctrl+V (anche Cmd+C e Cmd+V sul Mac) copiano uno o più cue e li incollano subito dopo l'ultimo cue selezionato (dopo i suoi cue, se è una sequenza). Il tasto destro ha «Copia» e «Incolla dopo l'ultimo selezionato» (grigia finché non copi qualcosa).

Il file del cue (tasto destro su un cue che non sia luci)
- «Rileva nel Finder» (Cmd+Maiusc+R): apre il Finder sul file del cue, o su tutti i file dei cue selezionati. Per una dissolvenza mostra il file del cue a cui punta.
- «Modifica originale» (Cmd+Maiusc+E): apre il file nel programma di modifica. Accanto alla voce si apre l'elenco dei programmi: l'editor preferito per quel tipo di file (audio, video, immagini), gli altri editor installati (Audition, Audacity, Premiere, DaVinci Resolve, Photoshop, GIMP…, mai i semplici lettori come QuickTime o Anteprima), gli ultimi scelti, «Scegli altra applicazione…» e l'elenco di tutti i programmi con ricerca. L'elenco resta aperto finché il mouse è sul menu o sull'elenco.
- Il programma scelto diventa l'editor preferito di quel tipo di file e si ricorda anche dopo il riavvio (si cambia anche in Impostazioni). Se non è più installato lo dice, senza errori.
- Quando salvi il file nel programma di modifica, il cue si aggiorna da solo (nuova durata, immagini e colonna sonora riletti). Il file è quello originale, non una copia; la riproduzione non si tocca.
- Nei dettagli del cue ci sono anche «✏ Modifica originale» e «🔍» accanto al nome del file.

Chiudere il progetto
- Ctrl+W (Cmd+W) chiude la finestra in primo piano; senza altre finestre aperte chiude il progetto. Ctrl+Maiusc+W lo chiude sempre. Chiede sempre conferma e, se ci sono modifiche, se salvarle; poi torna alla schermata di apertura.

Novità della 0.4.5

Il copione (Vista › «CUE + COPIONE», «CUE + COPIONE + PALCO»; Cmd+4 e Cmd+5)
- Due viste nuove: cue e copione affiancati, oppure cue, copione e palco (il palco più piccolo: cue e copione contano di più). Il copione si può anche staccare in una finestra a parte da portare su un altro schermo.
- Importa testi (txt, md, rtf, html, Word, OpenDocument) e PDF. Si crea una copia di lavoro salvata dentro lo show: il file originale non viene mai toccato. «Togli il copione» elimina solo la copia di lavoro, poi puoi importarne un altro.
- Si vede come un documento a pagine: fogli A4 bianchi, con lo zoom. Un PDF mantiene la sua impaginazione (pagina, posizione, rientri e dimensione di ogni riga); gli altri formati scorrono su fogli A4 (di un file Word non si leggono le pagine e i caratteri originali).
- Modalità lettura (normale): il testo non si cambia per sbaglio. «Modifica»: cambi il testo, aggiungi o togli battute, didascalie, attese, commenti e pagine, sottolinei, barri, metti in grassetto. «Salva» salva il progetto con la copia di lavoro.
- Collegare un cue: trascina il cue dalla lista su una parola (si evidenzia la parola) o a destra della riga (tutta la riga); oppure seleziona le parole e scegli «Collega a un cue» (uno esistente, uno nuovo, o un nuovo audio/video/immagine da un file). I colori sono quelli della palette dei cue.
- Un clic su una parola o riga collegata arma quel cue e porta il cursore della lista su di lui; doppio clic (in lettura) lo fa partire. A ogni GO il copione scorre fino alla riga del cue successivo («Segui»).
- Esporta il copione in PDF, txt, md, html, rtf; stampa tutto o solo un intervallo di pagine.
- Finestre staccate (copione, monitor DMX, timeline): nessun limite di dimensione, barra del titolo propria. Doppio clic: dimensione originale. Triplo clic: si riagganciano al pannello principale.
- La lista dei cue, quando è stretta accanto al copione, ha colonne più compatte.

Novità della 0.4.3.1

Lista dei cue: colonne regolabili
- Trascina il divisorio tra due colonne dell'intestazione per allargare quella a sinistra (quella a destra si restringe).
- Doppio clic sul divisorio: la colonna si adatta al testo più lungo che contiene (titoli dei brani, nomi dei file e destinazioni).
- Clic destro sull'intestazione: le colonne tornano come all'inizio.
- Larghezze minime: «N°» e «Poi» 30, «Attesa prima» e «Durata» 60 (come nell'originale). Le larghezze non si salvano ancora alla chiusura del programma.
- La lista dei cue è quella di sempre: la ricostruzione da zero fatta per errore è stata scartata.

Novità della 0.4.3 (rielencate qui)

Monitor DMX
- Una colonna per ogni canale DMX con barra, valore reale 0–255 e numero del canale: mostra quello che il programma sta davvero inviando, anche durante blackout e modifica dei keyframe. Un canale che cambia lampeggia.
- In sola lettura finché la riproduzione è in corso; con Esc e «Modifica» le barre diventano cursori da trascinare o scrivere (DMX o %), con ANNULLA e SALVA. Può stare in una finestra a parte (Stacca / Aggancia).

Finestre e comandi
- Cmd+W (Ctrl+W) chiude la finestra in primo piano e chiude il progetto solo se è lui la finestra davanti.
- Tasto destro su un cue luci: «Incolla impostazioni» copia nel cue (o in tutti quelli selezionati) le impostazioni copiate dalla dashboard.

Interfacce DMX USB
- Riconoscimento delle interfacce ENTTEC DMX USB Pro (nome, firmware) e ricerca dei fari RDM dietro di esse.

Novità della 0.4.2

Lista dei cue
- Cmd+A (Ctrl+A) seleziona tutti i cue; Canc o Backspace li elimina tutti insieme (un solo Cmd+Z li riporta indietro). C'è anche Modifica › «Seleziona tutti i cue».
- «Dissolvenza» con due o più cue scelti (audio, video, immagini, luci) apre la domanda: aggiungi una dissolvenza per ogni cue dopo l'ultimo selezionato; inserisci una dissolvenza dopo ogni cue; aggiungi una sola dissolvenza senza destinazione. I tasti 1, 2, 3 funzionano come scorciatoie e la scelta fatta per ultima resta evidenziata la volta dopo.

Copia e incolla attributi (tasto destro su un cue)
- «Copia attributi» (Cmd+Ctrl+C) copia tutto quello che è impostato in un cue: volume, dissolvenze, attese, luci, uscita audio…
- «Incolla attributi…» (Cmd+Ctrl+V), su un cue dello stesso tipo (audio con audio, video con video, luci con luci), apre una finestra con una spunta per ogni attributo, con accanto il valore copiato: puoi incollare tutto o solo alcune cose (solo il volume, solo la dissolvenza, solo i fari scelti con i loro valori…). Il pulsante «Ultimi usati» spunta gli attributi incollati l'ultima volta. Su più cue insieme in un solo passo di annulla. Su Windows e Linux le scorciatoie sono Ctrl+Maiusc+C e Ctrl+Maiusc+V.

PALCO: preset impianto luci
- Nella barra del PALCO c'è il pulsante «⭐ Preset» (lo stesso menu di «Aggiungi › Preset») e, nella colonna a sinistra, i preset impianto in memoria: un clic e l'impianto torna, con i fari, i nomi, gli indirizzi e le posizioni sul palco 3D (Cmd+Z per tornare indietro).
- Nel menu Preset: «Salva gli impianti in un file…» e «Carica impianti da un file…» (il formato è JSON), il pulsante 💾 su ogni preset per salvare solo quello, e lo stesso per i preset di cue. Caricando un file con un solo impianto, l'impianto viene richiamato subito nel workspace; con più impianti vanno in memoria e se ne richiama uno dal menu. Un preset con lo stesso nome viene sostituito: così un backup su Drive ripristina tutto.
- Anche le casse audio e la modalità audio dello show viaggiano con il preset e con il file. I preset salvati con le versioni precedenti non hanno le casse: richiamali, sistema le casse e aggiornali con ↻.

PALCO: casse audio e bilanciamento
- Nel pannello a destra, «Casse audio»: aggiungi, dai un nome e posiziona le casse (anche trascinandole sul palco in EDIT); si disegnano nella vista 3D e si salvano con lo show. Lì c'è anche «Audio dello show»: stereo, mono o surround.
- Su ogni cue audio, Dettagli › Audio › «Uscita audio»: modalità propria (o come lo show) e le casse a cui mandare il suono: tutte, solo sinistra, solo destra o un livello per ciascuna. Il surround riduce a stereo i file 5.1 e 7.1.
- Il programma suona su un'unica uscita stereo: ogni cassa diventa un bilanciamento sinistra/destra in base a dove la metti sul palco. L'uscita separata per ogni cassa (scheda audio multicanale) non c'è ancora.

Versione
- La versione passa a 0.4.2 (numero interno 402): le impostazioni salvate dalla 0.4.1 vengono solo aggiornate al nuovo numero, show e libreria fari non si toccano.

<!-- CHANGELOG_END -->

## Ricevi gli aggiornamenti via email

Iscriviti per ricevere un messaggio quando viene pubblicata una nuova versione, con il numero della release, l’elenco delle novità e il link diretto alla pagina ufficiale dei download. Puoi annullare l’iscrizione in qualsiasi momento dal link presente in ogni email.

[Iscriviti agli aggiornamenti di VDV_LIGHT PRO](https://buttondown.com/tibiletti)

## Scarica l'ultima versione

<!-- APP_VERSION_BLOCK_START -->
**Versione disponibile: v0.4.8** — il numero è riportato anche sui pulsanti. I pulsanti scaricano l'ultima build completata per ciascun sistema operativo.

[![Windows 64 bit — scarica v0.4.8](https://img.shields.io/badge/Windows%2064%20bit-Scarica%20v0.4.8-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/teotibi/VDV-LIGHT-PRO-Downloads/releases/download/v0.4.8/VDV_LIGHT.PRO.-.Windows.zip) [![Download Windows](https://img.shields.io/github/downloads/teotibi/VDV-LIGHT-PRO-Downloads/v0.4.8/VDV_LIGHT.PRO.-.Windows.zip?label=download&style=flat-square)](https://github.com/teotibi/VDV-LIGHT-PRO-Downloads/releases/tag/v0.4.8)

[![macOS Apple Silicon — M1, M2, M3, M4 — v0.4.8](https://img.shields.io/badge/macOS-M1%20%2F%20M2%20%2F%20M3%20%2F%20M4%20v0.4.8-111111?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/teotibi/VDV-LIGHT-PRO-Downloads/releases/download/v0.4.8/VDV_LIGHT.PRO-arm64.dmg) [![Download macOS Apple Silicon](https://img.shields.io/github/downloads/teotibi/VDV-LIGHT-PRO-Downloads/v0.4.8/VDV_LIGHT.PRO-arm64.dmg?label=download&style=flat-square)](https://github.com/teotibi/VDV-LIGHT-PRO-Downloads/releases/tag/v0.4.8)

[![macOS Intel — v0.4.8](https://img.shields.io/badge/macOS-Intel%20v0.4.8-555555?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/teotibi/VDV-LIGHT-PRO-Downloads/releases/download/v0.4.8/VDV_LIGHT.PRO-x86_64.dmg) [![Download macOS Intel](https://img.shields.io/github/downloads/teotibi/VDV-LIGHT-PRO-Downloads/v0.4.8/VDV_LIGHT.PRO-x86_64.dmg?label=download&style=flat-square)](https://github.com/teotibi/VDV-LIGHT-PRO-Downloads/releases/tag/v0.4.8)
<!-- APP_VERSION_BLOCK_END -->

[Altri download e versioni precedenti](https://github.com/teotibi/VDV-LIGHT-PRO-Downloads/releases)

## Installazione

### Windows

1. Scarica **VDV_LIGHT PRO — Windows.zip**.
2. Estrai tutto il contenuto in una cartella.
3. Avvia `VDV_LIGHT PRO.exe` dalla cartella estratta.

L'installer include ffmpeg e ffprobe per la riproduzione video.

### macOS

1. Scarica il DMG adatto al Mac: **Apple Silicon** per M1/M2/M3/M4 oppure **Intel** per i Mac Intel.
2. Apri il DMG e trascina **VDV_LIGHT PRO.app** in **Applicazioni**.
3. Espelli il DMG e avvia l'app. Se macOS mostra un avviso, fai clic destro sull'app in Applicazioni e scegli **Apri**.

Per riprodurre video su Mac serve ffmpeg, installabile con brew install ffmpeg. Audio, immagini, testi e luci funzionano senza ffmpeg.

## Cosa puoi fare

- Preparare e mandare cue con GO, barra spaziatrice, pause, attese, dissolvenze, gruppi e seguito automatico.
- Riprodurre audio, video, immagini e testi su uno schermo di uscita.
- Controllare luci DMX via Art-Net, sACN o interfaccia ENTTEC USB Pro.
- Creare e gestire patch e librerie di fari.
- Importare da QLab 5 cue, fari, indirizzi DMX e livelli.

Per segnalare un problema o proporre un miglioramento, apri una [segnalazione](https://github.com/teotibi/VDV-LIGHT-PRO/issues).
