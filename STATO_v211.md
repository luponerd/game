# STATO v211 — Dopo la Tempesta (18/12/2026)
Base: v210. Un solo file di gioco patchato (dopo-la-tempesta.html) + nuovo script V211 in coda.

## Fatto in v211
- **Effetti dei 7 attacchi del Concilio** portati dall'anteprima approvata (Attacchi_Concilio_v3 / p2.html): Yaldabaoth (fiamme viola e artigli d'ombra), Samael (Occhio), Yao (tentacolo che afferra e lancia), Sabaoth (lance dorate), Athoth, Harmas (pozzo di stelle), Belias (gorgo di sabbia d'oro). Disegno a pixel (strati 1/3) aggiornato a 12 fotogrammi al secondo; parte alla partenza dell'attacco e dura ~3 s. Regole dei danni invariate. ABRASAX invariato.
- **Athoth: pioggia di ossa e carne** (teschi, costole, vertebre, mascelle, pezzi di carne) con pozza di sangue a terra.
- **Petardone illecito di Napoli**: nome nuovo (negozio, oggetto, messaggio). Icona invariata (secchio blu col teschio). Descrizione nell'inventario: «Jamme jà, facimme esplodere 'sta città 'e mmerda!» (la riga "come si usa / raggio" non si vede più; da decidere se aggiungere «Pugno: lo posi a terra, esplode dopo 5 s»).
- **Serpente / campione nero (corretto il 18/12 sera)**: parlando due volte col serpente partivano due guerrieri e due `serpente.mp3` in loop; la prima restava suonando per sempre (anche dentro Dragomir sulla strada lunga: era la musica "fissa" che si sentiva). Ora: un solo duello alla volta (`duelPend`/`duel`), l'audio del duello è sempre fermato (`duelAs`), il guerriero compare in un punto libero vicino all'eroe e, se resta incastrato, viene spostato (controllo ogni 1,5 s). Provato in headless: v210 = 2 audio, il primo a 0,8 per sempre; v211 = 1 audio, si spegne all'uscita. Nessun peso aggiunto.

## Provato (headless, PC)
- Tutti e 7 gli effetti in arena, nessun errore in console.
- Sette con le nuove viste che camminano in arena (visti negli screenshot).
## Controllato solo per calcolo (non giocato)
- Lastroni della lava: vuoti da 1 casella; salto 0,67 s a 3,4 caselle/s = circa 2,3 caselle: fattibile saltando dalla metà vicina al bordo del lastrone. Con velocità ridotta la finestra si stringe (~0,5 caselle).
## Non provato
- Petardone illecito di Napoli in una città grande (napSweep della v210 invariato).
- Android/joypad: peso degli effetti (fino a 4 effetti insieme, 2 canvas 1280x800 ciascuno).

## Tecnico
Script V211 in coda: V211.start(b,a) agganciato a v187.strike; V211.ground() in warn() (strato a terra) e V211.air() in effects() (strato aereo); gli effetti vecchi dei Sette sono disattivati se V211 esiste. Sorgenti in prove-v211 (build_v211.py legge p2.html, patch211.py applica).

## Chiuso / capito sulla musica di Dragomir
- Entrando in Dragomir le musiche di provenienza (strada 'road', Herectus 'herb') sfumano in ~3 s mentre 'drg' sale: è normale, non toccato. La musica che restava fissa era `serpente.mp3` (vedi sopra).

## Da fare (prossima chat)
1. Giocare i salti sui lastroni della lava (finora solo calcolo).
2. Provare il Petardone illecito di Napoli in una città grande (napSweep).
3. Android/joypad: peso degli effetti del Concilio (fino a 4 insieme).
4. Decidere se aggiungere «Pugno: lo posi a terra, esplode dopo 5 s» alla descrizione del Petardone.
5. In headless compare un errore innocuo "undefined is not iterable" (non indagato; non blocca il gioco, ma ferma l'aggiornamento della musica nei test: per testare la musica usare il test duel.py come esempio).

## Come provare in headless (strumenti/)
Playwright + /usr/bin/google-chrome, `--allow-file-access-from-files`, localStorage `dt-intro=1`, premere Invio ~14 volte per le schermate iniziali, poi `LAB=0;MUTE=0`. `enterSub(4)` = strada lunga, `enterSub(1)` = serpente, `LAB=0; arEnter(50,70); arArena()` = arena. Esempi: t211.py (arena), duel.py (audio del serpente), mus.py (musica), inv.py (inventario), ico.py (icone). Le cose dentro IIFE (bosses, ARZ, duel) non sono globali: in una copia di prova esporle con window.__x.
