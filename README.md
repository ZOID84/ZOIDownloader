# ZOIDownloader

ZOIDownloader scarica video e audio da YouTube e da oltre 1000 altri siti: TikTok, Instagram, SoundCloud, Vimeo, Twitch, X e molti altri. È un programma per Windows con un'estensione per Chrome.

- **Estensione per Chrome**: apri un video e scaricalo con un clic, scegliendo la qualità o solo l'audio.
- **Finestra con la coda dei download**: incolla, trascina o copia i link (anche tanti insieme) e se ne occupa lei.
- **Playlist intere**, siti che chiedono l'accesso, aggiornamenti automatici.

Tutto resta sul tuo computer: non serve registrarsi e non c'è pubblicità.

## Scaricare

**[Scarica l'ultima versione (2.5.2)](https://github.com/ZOID84/ZOIDownloader/releases/latest)**: nella pagina, sotto *Assets*, clicca `ZOIDownloader-Setup-2.5.2.exe`.

Chi ha già ZOIDownloader 2.5 o successivo riceve gli aggiornamenti da solo: l'avviso compare nella finestra e nel popup dell'estensione.

## Installare

1. Avvia il Setup. ZOIDownloader non è firmato con un certificato a pagamento, quindi Windows può mostrare **"Windows ha protetto il PC"**: clicca **Ulteriori informazioni** e poi **Esegui comunque**. L'installazione è solo per il tuo utente e non chiede permessi di amministratore.
2. Scegli **Completa** (finestra con la coda, la tray e la cronologia, più l'estensione) oppure **Solo estensione**.
3. Alla fine si apre in Chrome una guida illustrata per attivare l'estensione. Chrome non permette ai programmi di installare estensioni da soli, quindi va fatto a mano, una volta sola: in `chrome://extensions` attiva **Modalità sviluppatore**, clicca **Carica estensione non pacchettizzata** e scegli la cartella `%LOCALAPPDATA%\Programs\ZOIDownloader\extension`.

Requisiti: Windows 10 o 11 a 64 bit e Google Chrome.

## Uso responsabile

Scarica solo contenuti che hai il diritto di salvare e rispetta il diritto d'autore e le condizioni d'uso dei siti. ZOIDownloader non aggira protezioni anticopia (DRM). Le condizioni d'uso complete si accettano durante l'installazione e si rileggono nella voce **Condizioni** della finestra.

## Novità delle versioni

### 2.5 (2.5.0 – 2.5.2)

- Aggiornamenti automatici: ZOIDownloader controlla una volta al giorno se c'è una versione nuova e, se confermi, si aggiorna e si riapre da solo (Impostazioni → Aggiornamenti). L'avviso compare anche nel popup dell'estensione, pure con l'installazione "Solo estensione".
- Link che chiedono l'accesso: nel riquadro dei link copiati hanno un lucchetto arancione, i collegamenti "Attiva l'accesso" e (per TikTok e Instagram) "Apri in SnapTik / SnapInsta", e il pulsante "Metti in attesa".
- Nuova sezione "In attesa dell'accesso" in cima alla coda, divisa per sito. Quando attivi l'accesso a un sito compare un avviso con Avvia / Visualizza / Più tardi: non parte nulla da solo.
- Riquadro dei link copiati: con più di 4 link, "Mostra tutti" li elenca tutti (con lo scorrimento oltre 6).
- Corretto l'avviso dei link copiati nella finestra, che usciva in parte dal bordo destro finché non si ridimensionava la finestra.
- Le miniature verticali (TikTok, Reels, Shorts) non sono più schiacciate: si vedono intere, con i lati sfocati.
- Condizioni d'uso e licenze dei componenti: da accettare durante l'installazione e sempre leggibili nella voce "Condizioni".
- Attivazione dell'estensione più semplice: alla fine dell'installazione si apre in Chrome una guida illustrata, con i pulsanti per copiare indirizzo e percorso.
- Account dei siti: prima di attivare un sito nelle Impostazioni dell'estensione compare un avviso da confermare (come vengono usati i cookie e il fatto che scaricare con il proprio account può essere contrario alle condizioni del sito).
- Guida: come superare l'avviso "Windows ha protetto il PC".
- Disinstallazione: se ZOIDownloader è aperto (anche nella tray) lo chiude prima, così non restano file da cancellare a mano. Alla fine propone di aprire Chrome per rimuovere anche l'estensione.
- Guida: dopo un aggiornamento basta riavviare Chrome per aggiornare anche l'estensione.
- Estensione: la versione si vede nel popup e nelle Impostazioni. Se il programma è già aggiornato ma Chrome usa ancora l'estensione di prima, un avviso chiede di riavviare Chrome.
- Installazione: «Verifica» riconosce subito l'estensione appena caricata in Chrome, senza dover aspettare e riprovare.

### 2.4 (2.4.0)

- Nuovo nome: ZOIDownloader (senza "for YouTube"), visto che scarica da oltre 1000 siti.
- La Guida e le Novità si leggono direttamente nella finestra (voci "Guida" e "Novità" in basso a sinistra). Guida riscritta.
- Installazione: pagina di benvenuto con una breve presentazione.
- Le notifiche di Windows mostrano il nome e l'icona di ZOIDownloader.
- Il riquadro dei link copiati compare subito anche per gli altri siti, con "Verifica del link…" mentre controlla che ci sia un video; se non c'è, la riga lo dice e sparisce. Il tempo per la chiusura parte solo a verifica finita.
- Icone dei siti (TikTok, SoundCloud, Vimeo...) nel riquadro, nella coda e nella cronologia, prese dal sito stesso e aggiornate ogni 30 giorni.
- Impostazioni → Account si aggiorna da solo quando attivi o disattivi un sito nell'estensione; c'è anche il pulsante per aggiornarlo a mano.

### 2.3 (2.3.0 – 2.3.2)

- L'estensione funziona anche sugli altri siti (TikTok, SoundCloud, Vimeo, Twitch, X, TED...): popup semplificato con tipo, qualità e formato audio; il download va nella coda della finestra (o nella finestrella, con l'installazione "Solo estensione").
- Siti che chiedono l'accesso: nelle Impostazioni dell'estensione, nuova sezione "Account". Attivando TikTok, Instagram, Facebook, X o Vimeo, l'estensione copia nel programma l'accesso già fatto in Chrome, da usare solo per quel sito. Dopo, Chrome può restare chiuso: anche i link incollati o copiati nella finestra (per esempio da WhatsApp) usano l'accesso salvato. Con Chrome aperto si aggiorna da solo; se scade, basta aprire il sito in Chrome.
- I cookie degli account sono salvati cifrati (DPAPI di Windows): solo il tuo utente, su questo PC, può leggerli. yt-dlp ne riceve una copia temporanea per ogni download, cancellata appena il download finisce.
- Se per 30 giorni non scarichi nulla da un sito, i suoi cookie si cancellano e il sito si disattiva da solo (riattivalo quando serve). Disattivando il sito, o con "Cancella i cookie salvati", vengono cancellati subito.
- Nelle Impostazioni della finestra ZOIDownloader, sezione "Account": per ogni sito si vede se l'accesso è salvato e quando è stato usato l'ultima volta, con il pulsante per cancellarlo (il sito si disattiva anche nell'estensione) e "Apri in Chrome" per attivare i siti nelle Impostazioni dell'estensione.
- Quando un download non riesce perché serve l'accesso, il motivo è scritto chiaramente; per TikTok e Instagram c'è il pulsante "Apri in SnapTik" / "Apri in SnapInsta", che copia il link e apre il sito nel browser.
- I link copiati di siti che chiedono l'accesso vengono proposti lo stesso nel riquadro, con la nota "serve l'accesso al sito".

### 2.2 (2.2.0)

- La finestra ZOIDownloader scarica anche da altri siti oltre a YouTube (oltre 1000, tutti quelli supportati da yt-dlp): SoundCloud, TikTok, Twitch, X, Dailymotion, TED, Bandcamp, RaiPlay e altri. Video, solo audio e playlist, con le stesse impostazioni.
- Il riquadro dei link copiati compare anche per i siti video più comuni, solo se il link contiene davvero un video o una playlist. Gli altri siti funzionano incollando o trascinando il link.
- Più link copiati uno dopo l'altro si accumulano nello stesso riquadro, con la × per togliere quelli copiati per sbaglio; "Aggiungi" e "Solo audio" valgono per tutti.
- Per un video dentro una playlist si sceglie "Solo questo video" o "Tutta la playlist", con nome, numero di video e copertina.
- Un link ignorato, se lo ricopi, viene proposto di nuovo.

### 2.1 (2.1.0 – 2.1.2)

- Impostazioni dei download: tipo (video o solo audio), qualità, codec, formato e bitrate audio, lingua, audio separato e opzioni delle playlist. Sono le stesse nell'estensione (icona ⚙ nel popup, oppure tasto destro sull'icona → Opzioni) e nella finestra ZOIDownloader: cambiandole da una parte valgono anche dall'altra.
- Le playlist partono da "Solo audio", i video singoli da "Video" (si può cambiare nelle Impostazioni).
- Nel popup non ci sono più le caselle "Usa come predefinito": i predefiniti già scelti sono stati portati nelle Impostazioni.
- "Ricorda le scelte fatte su ogni video" si attiva o disattiva nelle Impostazioni (disattivata all'inizio), con il pulsante per dimenticare le scelte salvate.
- Nella finestra, i link incollati partono "Come da impostazioni".
- Quando copi un link di YouTube compare un riquadro in basso a destra, sopra le altre finestre, con titolo e miniatura del video: Aggiungi, Solo audio o Ignora, senza dover aprire ZOIDownloader. Rispondendo al riquadro o all'avviso nella finestra scompaiono entrambi. Una sottile barra in basso mostra quanto manca alla chiusura; col mouse sopra si ferma.
- Il riquadro non compare sopra giochi, film o presentazioni a schermo intero: un punto arancione sull'icona nella tray avvisa che ci sono link in attesa.
- Nelle Impostazioni della finestra: "Avviso dei link copiati fuori dalla finestra" (se la finestra è chiusa o dietro, sempre, mai).

### 2.0 (2.0.0 – 2.0.2)

- Nuova finestra ZOIDownloader con la coda dei download: puoi avviare un download mentre un altro è ancora in corso.
- I download dall'estensione finiscono nella coda (l'estensione resta veloce come prima).
- Pausa, ripresa, annulla e ordine della coda trascinando le righe.
- Incolla più link di YouTube insieme, trascinali nella finestra, oppure copiali: la finestra propone di aggiungerli alla coda.
- Alla X si sceglie se ridurre la finestra nella tray (i download continuano) o chiudere l'app; la scelta si può ricordare.
- Chiudendo l'app i download vanno in pausa (con avviso) e ripartono da dove erano arrivati alla riapertura.
- Cronologia dei download completati.
- Impostazioni: download simultanei, cartella predefinita (senza "Salva con nome"), sempre in primo piano, tema chiaro o scuro.
- Durante l'installazione si sceglie tra "Completa" (finestra con la coda dei download) e "Solo estensione" (ogni download apre la sua finestrella, come nella 1.8). Rilanciando il Setup si può cambiare.
- Estensione: ogni video nuovo parte da "Video" invece di ripetere l'ultima scelta.

### 1.8

- Playlist: i video il cui file è stato cancellato dalla cartella vengono riscaricati (prima risultavano "già presenti").
- Funziona anche sulle cartelle scaricate con le versioni precedenti: i file vengono riconosciuti dal titolo.
- Corretti i nomi dei file con caratteri speciali (virgolette, due punti...) comunicati in modo errato da yt-dlp.

### 1.7

- Playlist: elenco dei video con le caselle per scegliere quali scaricare (all'inizio sono tutti spuntati).
- Pulsanti "Seleziona tutti" e "Deseleziona tutti".
- Maiusc+clic per spuntare o togliere un intervallo di video in un colpo solo.
- Ricerca nei titoli per trovare i video nelle playlist lunghe.
- I file mantengono il numero che il video ha nella playlist.

### 1.6

- Playlist: download simultanei, da 1 a 10 (3 di base). Con 4 download una playlist si scarica circa 3 volte più in fretta.
- Avviso quando si sceglie più di 4: YouTube potrebbe rallentare o bloccare per un po' i download.
- La finestra di avanzamento mostra i video in corso, ognuno con la sua percentuale, e il totale completato.

### 1.5

- Download di intere playlist: dalla pagina della playlist oppure da un video aperto dentro una playlist ("Solo questo video" / "Tutta la playlist").
- Qualità massima e codec preferito per i video; MP3, M4A o Opus per l'audio.
- File con il titolo del video, numerati nell'ordine della playlist, in una cartella con il nome della playlist (entrambe le opzioni si possono disattivare).
- Rilanciando la stessa playlist nella stessa cartella, i video già scaricati vengono saltati.
- Riepilogo finale con i video saltati e il motivo (privato, rimosso, bloccato nel tuo paese...).

### 1.4

- yt-dlp si aggiorna da solo una volta al giorno.
- Se YouTube cambia qualcosa e un download fallisce, il programma aggiorna yt-dlp (prima la versione stabile, poi la nightly) e riprova.
- Installer: il pulsante "Apri le estensioni di Chrome" apre Chrome nel profilo usato per ultimo e copia l'indirizzo chrome://extensions negli appunti.

### 1.3

- Nuovo nome: ZOIDownloader for YouTube.
- Installer per Windows, con tutto il necessario incluso (yt-dlp, ffmpeg, deno) e la guida per attivare l'estensione in Chrome.

### 1.2

- Nuova icona (freccia su cerchio rosso).
- Elenco delle tracce audio con codec, bitrate e lingua; il bitrate MP3 non può superare quello originale.
- Scelta della lingua dell'audio, valida anche per i video.
- Il pulsante si abilita solo dopo la lettura dei formati.
- Memoria delle scelte per ogni video e formati predefiniti ("Usa come predefinito"), con avviso se non disponibili.
- Opzione "Salva anche l'audio separato".
- La finestra di avanzamento si apre in primo piano.

### 1.1

- Scelta tra video e solo audio.
- Elenco delle risoluzioni realmente disponibili, con codec (AV1, VP9, H.264), HDR, fps e dimensione stimata.
- Finestra "Salva con nome" per ogni download.
- Nessuna finestra del prompt dei comandi durante il download.
- Finestra di avanzamento con Annulla, Apri cartella, Apri file e l'opzione "Sempre in primo piano".

### 1.0

- Prima versione: scarica il video di YouTube aperto con un clic.

## Licenza e componenti

ZOIDownloader è distribuito con licenza **GNU GPL versione 3**; il codice sorgente è incluso nell'installazione (cartelle `sorgenti` ed `extension`).

Usa questi componenti, ciascuno con la propria licenza: [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [FFmpeg](https://ffmpeg.org) (GPL v3), [Deno](https://deno.com) (MIT), [Python](https://www.python.org) (PSF), [Qt for Python](https://www.qt.io/qt-for-python) (LGPL v3), [QFluentWidgets](https://qfluentwidgets.com) (GPL v3), [PyInstaller](https://pyinstaller.org) (GPL v2 con eccezione).
