# STATO v210 — Dopo la Tempesta (18/12/2026)
Base: v209. Un solo file di gioco patchato (+ campo-base.html per Dragan).

## Fatto in v210
- **Fiume di lava (SUB 7), mappa B**: piazza di partenza in pietra, ponte gotico con pilastri (rialzato solo nella grafica, quota reale invariata), rampa in salita/discesa, lava più larga nella zona delle statue, massi sul pavimento e nella lava, lava con più bolle.
- **6 statue** (regina in trono, Anubi, Kali a sinistra; speculari più scure a destra) su isole 8x8, raggiungibili saltando sui **lastroni 2x2** (vuoti da ~1 casella).
- **Guardiani** (3 scheletri per statua) che orbitano come satelliti; se ti avvicini ti inseguono. Finché ne resta uno vivo la statua non si ispeziona.
- **Bottino con INT** (una volta per statua): sinistra regina = Corazza dell'ultimo martire, Anubi = Anello di Esculapio, Kali = Mannaia del primario + un papiro; destra = rame + munizioni (9mm / 44 / 308).
- **Caduta nella lava**: danno moderato (10% PV, min 12; metà con Sandali exo), ritorno all'ultimo punto sicuro, mai la morte. Gesù immune.
- **Inferno (vallata di Gesù)**: 15 statue NERE riciclate (ostacoli), 90 sassi sulle rive, ~340 bolle (prima 150), più sassi nella lava.
- **Sette**: nuovi sprite fronte/retro/lato, camminata con tentacoli in ritardo, fronte quando attaccano; **furia sotto metà vita** (attacchi più rapidi, danno x1.5, aura).
- **Archontiani** (oro, azzurro, nero, argento elite): vista laterale. **ABRASAX**: vista laterale e di spalle.
- **Dragan**: menu azzurro (nome in grassetto, prezzo a pillola), solo nel negozio; ring invariato. Suono dei soldi anche quando vinci al ring.
- **Dragomir**: cursore ben visibile (bordo arancio spesso + alone + sfondo).
- **Petardo napoli**: dopo gli anelli, un completamento (max 3 strati, entro RAD+3) che abbatte gli edifici rimasti toccati a metà. Causa esatta dei "4 edifici" non riprodotta: da verificare.

## Non fatto
- Effetti visivi degli attacchi del Concilio (Attacchi_Concilio_v3): nello zip mancava p2.html, restano quelli attuali. "Pioggia di ossa" di Athoth non portata.
- Fiume_di_lava_lastroni.png assente (bastava la mappa B).

## Da provare (Android/joypad e PC)
- Salto tra lastroni: se i vuoti sono troppo larghi/stretti lo regolo.
- Scena Concilio con i Sette che camminano (non testata in arena: solo test delle viste).
- Petardo napoli in una città grande.

## Tecnico
Nuovo script `V210` in coda a dopo-la-tempesta.html. Patch a testo: arDraw (laterali), bossDraw (viste+tentacoli), bossStep (furia), valScene/mkVal (Inferno), lavaBub, napoBoom (napSweep). Peso: +~0,9 MB di immagini base64; il costo a runtime è basso (lava ridisegna come prima).
