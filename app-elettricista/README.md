# Assistente elettricista

App web per elettricisti con chat Claude integrata. Un solo file: `index.html`.

## Cosa fa

- **Quadro delle modalità**: si sceglie la modalità azionando un interruttore sul quadro disegnato.
  - Ricerca guasti: diagnosi passo-passo con le misure da fare e i valori attesi.
  - Installazione: collegamenti, colori dei conduttori, schemi testuali, verifiche finali.
  - Normativa: CEI 64-8, DM 37/08, CEI 11-27 e altre, distinguendo legge, norma e regola d'arte.
  - Calcoli: corrente d'impiego, sezione, interruttore e caduta di tensione.
  - Materiali: elenco materiali in tabella e stima delle ore.
- **Foto**: si può allegare la foto di un quadro o di un cablaggio.
- **Dati impianto**: sistema (TT, TN…), alimentazione e ambiente, inviati con ogni domanda.
- **Calcolatore linee** (funziona anche senza Claude): da potenza, lunghezza e sistema ricava Ib,
  interruttore In, sezione minima (portata in posa B1, rame PVC, 30 °C) e caduta di tensione.
  Claude usa gli stessi calcoli come strumenti quando risponde.
- **Storico interventi**: le conversazioni sono salvate in modo privato nell'account Claude di chi usa l'app.

Gli avvisi di sicurezza nelle risposte compaiono in un riquadro con la banda gialla e nera.

## Dove gira

La pagina usa le funzioni degli artifact di claude.ai (`claude.use("sample")` per la chat,
`claude.use("db")` per lo storico). Va aperta da claude.ai; aperta come file locale mostra
l'interfaccia e il calcolatore, ma la chat resta disattivata.

I valori di portata sono indicativi (IEC 60364-5-52, metodo B1): vanno applicati i fattori di
correzione e verificato il cortocircuito. Le risposte non sostituiscono misure, verifiche e norme.
