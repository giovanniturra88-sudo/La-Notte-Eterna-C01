---
type:
  - "[[Creatura]]"
  - "[[Solitario]]"
aliases:
 - "Dragon Mother Mitera"
Titolo Inglese: Dragon Mother Mitera
---

## Madre Drago Mitera
* **Descrizione:** Un drago gargantuesco a sette teste, con squame di diamante scintillanti che brillano con ogni colore dell'arcobaleno.
* **Rango:** 4 (Solitario)
* **Difficoltà:** 16
* **Soglie di Danno:** 35/65
* **Punti Ferita:** 12 | **Stress:** 10
* **Esperienza:** Antico +5
* **Attacchi:**
 * **Morso e Taglio:** +8 | Ravvicinata | 4d10+10 fisico
* **Tratti e Capacità:**
 * **Inesorabile (3) - Passiva:** Mitera può diventare protagonista fino a tre volte per turno del GM. Spendere Paura come di consueto per renderla protagonista.
 * **Pelle di Diamante - Passiva:** Conto alla Rovescia (7). Quando Mitera appare per la prima volta, attiva il conto alla rovescia. Mitera guadagna un bonus alla sua Difficoltà pari al valore attuale del dado del conto alla rovescia. Si riduce tramite la capacità "Sette Teste" di Mitera. Quando il conto alla rovescia scatta, Mitera diventa *Vulnerabile* e guadagna un bonus di +2 ai tiri d'attacco.
 * **Soffio Elementale - Azione:** Marcare uno Stress per far scatenare a Mitera energia elementale da una testa a tua scelta:
 1. **Fuoco.** Infliggi 4d12 danni magici a 1d4+1 bersagli entro distanza Ravvicinata. I bersagli che subiscono danni devono marcare una Casella Armatura o 2 PF aggiuntivi.
 2. **Fulmine.** Infliggi 4d12 danni magici a 1d6 bersagli entro distanza Lontana, purché ogni bersaglio oltre il primo sia entro distanza Ravvicinata del bersaglio precedente.
 3. **Acido.** Ogni PG davanti a Mitera entro distanza Ravvicinata deve effettuare un Tiro Reazione di Agilità. I bersagli che falliscono devono marcare 2 Caselle Armatura e 2 PF. I bersagli che riescono devono marcare una Casella Armatura e un PF.
 4. **Veleno.** Una miasma di gas tossico di palude *Maledice* tutti i bersagli entro distanza Ravvicinata di Mitera. Mentre è *Maledetto*, un bersaglio ha svantaggio sui tiri di azione finché non marca 1d4 Stress per rimuovere la condizione.
 5. **Ghiaccio.** Ogni bersaglio davanti a Mitera entro distanza Ravvicinata subisce 4d8+8 danni magici ed è *Trattenuto* dal ghiaccio finché non si libera con un Tiro Forza riuscito. Inoltre, quest'area si congela e un PG deve superare un Tiro Reazione di Agilità per attraversarla.
 6. **Oscurità.** Una nuvola di ombra magica riempie un'area entro distanza Ravvicinata. Le creature all'interno della nuvola, tranne Mitera, sono *Vulnerabili* e hanno svantaggio sui tiri di azione che si basano sulla vista. La nuvola si dissipa quando questa opzione di Soffio Elementale viene rimossa dalla capacità "Sette Teste" di Mitera.
 7. **Luce.** Un raggio di pura energia luminosa infligge 28 danni magici diretti a ogni creatura in una linea entro distanza Remota.
 * **Sferzata della Coda - Azione:** Spendere una Paura per attaccare tutti i bersagli entro distanza Ravvicinata. I bersagli contro cui l'attacco ha successo subiscono 2d20+10 danni fisici e vengono respinti a distanza Lontana. I bersagli che marcano PF da questo attacco diventano *Vulnerabili* finché non rimuovono un PF. I bersagli contro cui l'attacco è fallito devono marcare uno Stress.
 * **Spaventosa - Reazione:** Quando Mitera effettua un tiro d'attacco riuscito contro un PG o un PG fallisce un tiro entro distanza Lontana, guadagni una Paura.
 * **Sette Teste - Reazione:** Quando Mitera subisce danni, tira un d8. Rimuovi permanentemente l'opzione di "Soffio Elementale" che corrisponde al risultato. Con un risultato di 8, o se l'opzione corrispondente è già stata rimossa, riduci il conto alla rovescia di Pelle di Diamante (vedi "Pelle di Diamante").

```statblock
layout: DaggerHeart Nemici
name: "Madre Drago Mitera"
description: "Un drago gargantuesco a sette teste, con squame di diamante scintillanti che brillano con ogni colore dell'arcobaleno."
tier: "4"
ruolo: "Solitario"
difficolta: "16"
hp: "12"
stress: "10"
esperienza: "Antico +5"
soglia_danni: "35/65"
attacchi:
  - name: "Morso e Taglio"
    desc: "**+8** | Ravvicinata | **4d10+10** fisico"
tratti:
  - name: "Inesorabile (3)"
    desc: "*- Passiva:* Mitera può diventare protagonista fino a tre volte per turno del GM. Spendere Paura come di consueto per renderla protagonista."
  - name: "Pelle di Diamante"
    desc: "*- Passiva:* Conto alla Rovescia (7). Quando Mitera appare per la prima volta, attiva il conto alla rovescia. Mitera guadagna un bonus alla sua Difficoltà pari al valore attuale del dado del conto alla rovescia. Si riduce tramite la capacità 'Sette Teste' di Mitera. Quando il conto alla rovescia scatta, Mitera diventa *Vulnerabile* e guadagna un bonus di +2 ai tiri d'attacco."
capacita_speciali:
  - name: "Soffio Elementale"
    desc: "*- Azione:* Marcare uno Stress per far scatenare a Mitera energia elementale da una testa a tua scelta: Fuoco, Fulmine, Acido, Veleno, Ghiaccio, Oscurità, Luce."
  - name: "Sferzata della Coda"
    desc: "*- Azione:* Spendere una Paura per attaccare tutti i bersagli entro distanza Ravvicinata. I bersagli contro cui l'attacco ha successo subiscono 2d20+10 danni fisici e vengono respinti a distanza Lontana. I bersagli che marcano PF da questo attacco diventano *Vulnerabili* finché non rimuovono un PF. I bersagli contro cui l'attacco è fallito devono marcare uno Stress."
  - name: "Spaventosa"
    desc: "*- Reazione:* Quando Mitera effettua un tiro d'attacco riuscito contro un PG o un PG fallisce un tiro entro distanza Lontana, guadagni una Paura."
  - name: "Sette Teste"
    desc: "*- Reazione:* Quando Mitera subisce danni, tira un d8. Rimuovi permanentemente l'opzione di 'Soffio Elementale' che corrisponde al risultato. Con un risultato di 8, o se l'opzione corrispondente è già stata rimossa, riduci il conto alla rovescia di Pelle di Diamante."
```

> **Fonte:** *Daggerheart: Hope & Fear* (EN), r.9348 (ATK), r.9347 (Difficoltà), TOC r.5984; *Daggerheart SRD 2.0* (EN), r.20842 (ATK), r.20841 (Difficoltà).
