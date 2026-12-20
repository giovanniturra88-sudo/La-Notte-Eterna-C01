---
type: Personaggio Giocante
id: laguz
aliases:
  - Laguz il Wiloi
statblock: true
atlas-template: laguz-6a9c2e
name: Laguz
image: docs/04_Risorse/Pictures/laguz_token_pic.jpg
level: 1
campagna: "[[La Notte Eterna]]"
livello: 1
giocante: Da compilare
status: Attivo
provenienza: "[[Magocrazia di Nü]]"
ascendenza: "[[Wiloi]]"
comunita: "[[Loreborne]]"
classe: "[[Wizard]]"
sottoclasse: "[[Scuola della Conoscenza]]"
tratto_incantatore: Conoscenza
immagine: "[[../../04_Risorse/Pictures/wiloi_player_pic.jpg]]"
hp: 5
evasion: 11
major_threshold: 7
severe_threshold: 13
stress: 6
hope: 5
hope_max: 6
armor: 3
armor_max: 3
equipped_armor: Mage Robes
armor_feature: Abito da incantatore; Rune Shield +1 Armatura
class: Wizard
subclass: Scuola della Conoscenza
ancestry: Wiloi
community: Loreborne
domains: Codice, Splendore
casting_trait: Conoscenza
origin: Magocrazia di Nü
player: Da compilare
description: >-
  Mago Wiloi della Scuola della Conoscenza, proveniente dalla Magocrazia di Nü.
  Il suo compagno Yamyam, Elas, ha assunto la forma di un furetto.
traits:
  agility: -1
  strength: 0
  finesse: 0
  instinct: 1
  presence: 1
  knowledge: 2
experiences:
  - name: Percepire Menzogne
    modifier: 2
  - name: Interesse verso la Vera Magia
    modifier: 2
weapons:
  - id: runelock-pistol
    name: Runelock Pistol
    trait: knowledge
    range: Far
    hands: 1
    role: Primary
    attack_roll: "+2"
    damage: 1d6+3
    damage_type: magic
  - id: rune-shield
    name: Rune Shield
    trait: knowledge
    range: Melee
    hands: 1
    role: Secondary
    attack_roll: "+2"
    damage: 1d4
    damage_type: physical
    feature: "+1 Armor Score"
domain_cards:
  - name: Libro di Ava
    domain: Codice
    level: 1
    recall_cost: 2
    text: "Comprende Potere Spingente, Armatura di Tava e Punta di Ghiaccio. Tiri, danni e portate sono registrati nelle singole azioni."
  - name: Libro di Tyfar
    domain: Codice
    level: 1
    recall_cost: 2
    text: "Comprende Fiamma Selvaggia, Mano Magica e Nebbia Misteriosa. Tiri, danni e portate sono registrati nelle singole azioni."
  - name: Proiettile di Luce
    domain: Splendore
    level: 1
    recall_cost: 1
    cost: 1 Speranza
    range: Lontana
    roll: "+2"
    damage: d8+2
    text: In caso di successo il bersaglio diventa Vulnerabile e brilla finché la condizione non viene rimossa.
inventory:
  - name: Torcia
  - name: Corda
    quantity: 20 metri
  - name: Provviste base
  - name: Pozione di Salute Minore
    quantity: 1
    effect: Elimina 1d4 Punti Ferita
    consumable: true
  - name: Grande Tomo
    purpose: Annotare gli incantesimi
  - name: Lettera mai aperta
  - name: Boccetta vuota
    inscription: MR
    traces: Formaldeide
    acquired: Prima sessione
    quest_item: true
currency: Da registrare
feature_uses:
  - id: keen-senses
    name: Sensi Acuti
    max: 1
    used: 0
actions:
  - name: Potere Spingente
    source: Libro di Ava
    range: Mischia
    roll: "+2"
    damage: d10+2
    text: In caso di successo infliggi danni magici e spingi il bersaglio fino a Lontana.
  - name: Armatura di Tava
    source: Libro di Ava
    cost: 1 Speranza
    text: Concede +1 Armatura fino alla prossima pausa o al prossimo utilizzo.
  - name: Punta di Ghiaccio
    source: Libro di Ava
    range: Da definire
    roll: "+2"
    damage: d6
    text: Effettua un Tiro Incantesimo con Difficoltà 12; in caso di successo infliggi d6 danni fisici.
  - name: Fiamma Selvaggia
    source: Libro di Tyfar
    range: Mischia
    roll: "+2"
    damage: 2d6
    text: Colpisci fino a tre avversari; ogni bersaglio colpito marca anche 1 Stress.
  - name: Mano Magica
    source: Libro di Tyfar
    range: Lontana
    text: Evoca una mano magica entro Lontana.
  - name: Nebbia Misteriosa
    source: Libro di Tyfar
    range: Prossima
    roll: "+2"
    text: Effettua un Tiro Incantesimo con Difficoltà 13; in caso di successo oscura pesantemente un'area entro Prossima.
  - name: Non Stavolta
    source: Classe
    cost: 3 Speranze
    range: Lontana
    text: Costringi un nemico a ripetere un tiro di attacco o danno.
  - name: Adepto
    source: Sottoclasse
    cost: 1 Stress invece di 1 Speranza
    text: Usando un'Esperienza, raddoppia il suo modificatore.
class_features:
  - name: Prestidigitazione
    text: Produci a piacimento effetti magici innocui e sottili.
  - name: Strani Schemi
    text: Il numero scelto è 8. Quando ottieni 8 su un Dado Dualità, guadagni 1 Speranza o rimuovi 1 Stress.
  - name: Non Stavolta
    text: Spendi 3 Speranze per costringere un nemico entro Lontana a ripetere un tiro di attacco o danno.
ancestry_features:
  - name: Sensi Acuti
    text: Una volta per scena, ottieni Vantaggio a un tiro di Istinto per individuare minacce o creature in agguato.
  - name: Anima Gemella
    text: Puoi evocare Elas e comandarlo con un Tiro di Incantesimo.
community_features:
  - name: Erudito
    text: Hai Vantaggio sui tiri riguardanti storia, cultura o politica di una persona o luogo importante.
subclass_features:
  - name: Preparato
    text: Possiedi una carta dominio aggiuntiva dello stesso livello o inferiore.
  - name: Adepto
    text: Con un'Esperienza puoi marcare Stress invece di spendere Speranza e raddoppiare il modificatore.
companion:
  - name: Elas
    kind: Yamyam
    form: Furetto
    command_trait: Conoscenza
    text: Frammento dell'anima di Laguz.
session_log:
  - session: Inizio campagna
    hp: 5/5
    stress: 0/6
    hope: 2/6
    text: Valori iniziali della scheda.
  - session: Dopo la prima sessione
    hp: 5/5
    stress: 0/6
    hope: 5/6
    text: Dati aggiornati dalla scheda Atlas.
atlas:
  kind: player-character
  collection: La Notte Eterna C01
  token_image: "docs/04_Risorse/Pictures/wiloi_player_pic.jpg"
  resources:
    hp:
      current: 5
      max: 5
    stress:
      current: 0
      max: 6
    hope:
      current: 5
      max: 6
      starting: 2
    armor:
      current: 3
      max: 3
  defense:
    evasion: 11
    major_threshold: 7
    severe_threshold: 13
  traits:
    agility: -1
    strength: 0
    finesse: 0
    instinct: 1
    presence: 1
    knowledge: 2
  dice:
    duality: 2d12
  range_bands:
    - Melee
    - Very Close
    - Close
    - Far
    - Very Far
  experiences:
    - name: Percepire Menzogne
      modifier: 2
    - name: Interesse verso la Vera Magia
      modifier: 2
  weapons:
    - id: runelock-pistol
      name: Runelock Pistol
      trait: knowledge
      range: Far
      hands: 1
      role: Primary
      damage: 1d6+3
      damage_type: magic
      attack_roll: "+2"
      reload:
        roll: 1d6
        on_result: 1
        mark_stress: 1
    - id: rune-shield
      name: Rune Shield
      trait: knowledge
      range: Melee
      hands: 1
      role: Secondary
      damage: 1d4
      damage_type: physical
      attack_roll: "+2"
      feature: "+1 Armor Score"
  armor:
    id: mage-robes
    name: Mage Robes
    base_thresholds:
      major: 4
      severe: 10
    armor_score: 2
    trait_bonus: knowledge
    level_bonus: 1
    final_thresholds:
      major: 7
      severe: 13
  domain_cards:
    - name: Libro di Ava
      domain: Codice
      level: 1
      recall_cost: 2
    - name: Libro di Tyfar
      domain: Codice
      level: 1
      recall_cost: 2
    - name: Proiettile di Luce
      domain: Splendore
      level: 1
      recall_cost: 1
  inventory:
    - name: Torcia
    - name: Corda
      quantity: 20 metri
    - name: Provviste base
    - name: Pozione di Salute Minore
      quantity: 1
      effect: Elimina 1d4 Punti Ferita
      consumable: true
    - name: Grande Tomo
      purpose: Annotare gli incantesimi
    - name: Lettera mai aperta
    - name: Boccetta vuota
      inscription: MR
      traces: Formaldeide
      acquired: Prima sessione
      quest_item: true
  companion:
    id: laguz-elas
    token_id: token-elas-laguz
    name: Elas
    kind: Yamyam
    form: Furetto
    command_trait: knowledge
---
	
# Laguz

![[../../04_Risorse/Pictures/wiloi_player_pic.jpg]]

Mago [[Wiloi]] della [[Scuola della Conoscenza]], proveniente dalla [[Magocrazia di Nü]]. Il suo yamyam, **Elas**, ha assunto la forma di un furetto.

> [!info] Stato Atlas
> Scheda Atlas nativa: HP, Stress, Speranza, Armatura, Evasione e soglie. Per aggiornare le risorse dal token, collega a questa scheda il token di Laguz.

## Identità

| Campo | Valore |
|---|---|
| Ascendenza | [[Wiloi]] |
| Comunità | [[Loreborne]] |
| Classe | [[Wizard]] |
| Sottoclasse | [[Scuola della Conoscenza]] |
| Tratto d'incantesimo | **Conoscenza** |
| Provenienza | [[Magocrazia di Nü]] |
| Livello | 1 |

## Risorse

| Risorsa | Corrente | Massimo |
|---|---:|---:|
| Punti Ferita | 5 | 5 |
| Stress | 0 | 6 |
| Speranza | 5 | 6 |
| Slot Armatura | 3 | 3 |

| Evasione | Soglia Maggiore | Soglia Grave |
|---:|---:|---:|
| 11 | 7 | 13 |

## Tratti

| Agilità | Forza | Astuzia | Istinto | Presenza | Conoscenza |
|---:|---:|---:|---:|---:|---:|
| -1 | 0 | 0 | +1 | +1 | +2 |

## Esperienze

- **Percepire Menzogne +2**
- **Interesse verso la Vera Magia +2**

Una normale Esperienza richiede 1 Speranza. Con **Adepto**, Laguz può invece marcare 1 Stress e raddoppiare il modificatore dell'Esperienza.

## Scheda interattiva Atlas

Atlas mostra qui la scheda nativa; i valori tracciati vengono aggiornati dalla scheda o dal token collegato.

```atlas-statblock
```

Per un tiro con **Vantaggio**, fai Shift+clic sul valore `+2` accanto a **Tiro 2d12** nella scheda Atlas, oppure seleziona **Roll with advantage** con il tasto destro. Atlas tira i Dadi Dualità come `d12 Paura + d12 Speranza +2` e aggiunge automaticamente un `d6`.

Per **Svantaggio**, fai Alt+clic sulla formula oppure seleziona **Roll with disadvantage** con il tasto destro. In questo caso Atlas sottrae automaticamente un `d6`.

Il Vantaggio e lo Svantaggio si applicano al tiro d'attacco o d'incantesimo, non al tiro di danno separato.

## Attacco principale

### Runelock Pistol

- **Tiro:** Conoscenza, `2d12 + 2` con i Dadi Dualità (d12 Paura + d12 Speranza)
- **Portata:** Lontana
- **Danno:** `1d6 + 3` magico
- **Mani:** 1
- **Ricarica:** dopo un attacco, tira `1d6`; con 1 Laguz marca 1 Stress per ricaricare.

## Arma secondaria

### Rune Shield

- **Tiro:** Conoscenza, `2d12 + 2` con i Dadi Dualità (d12 Paura + d12 Speranza)
- **Portata:** Mischia
- **Danno:** `1d4` fisico
- **Mani:** 1
- **Protettivo:** +1 al Punteggio di Armatura.

## Armatura

### Mage Robes

- **Punteggio di Armatura base:** 2
- **Soglie base:** 4 Maggiore / 10 Grave
- **Incantesimo:** aggiunge il tratto d'Incantatore Conoscenza (+2), portando le soglie base a **6 / 12**
- **Livello:** al primo livello aggiunge +1 a entrambe, per soglie finali di **7 / 13**
- **Rune Shield:** aggiunge +1 al Punteggio di Armatura, per un totale di **3 slot**

## Carte dominio

### Codice

- [[Libro di Ava]]
  - **Richiamo:** 2
  - **Potere Spingente:** Tiro Incantesimo in Mischia; in caso di successo, `d10+2` danni magici e spinge fino a Lontana.
  - **Armatura di Tava:** spendi 1 Speranza per concedere +1 Armatura fino alla prossima pausa o finché non si usa di nuovo questa capacità.
  - **Punta di Ghiaccio:** Tiro Incantesimo con Difficoltà 12; in caso di successo, `d6` danni fisici.
- [[Libro di Tyfar]]
  - **Richiamo:** 2
  - **Fiamma Selvaggia:** Tiro Incantesimo contro fino a tre avversari in Mischia; ogni bersaglio colpito subisce `2d6` danni magici e marca 1 Stress.
  - **Mano Magica:** evoca una mano magica entro Lontana.
  - **Nebbia Misteriosa:** Tiro Incantesimo con Difficoltà 13; oscura pesantemente un'area entro Prossima.

### Splendore

- [[Proiettile di Luce]]
  - **Richiamo:** 1
  - **Azione:** Tiro Incantesimo entro Lontana; in caso di successo, spendi 1 Speranza per infliggere `d8+2` danni magici. Il bersaglio diventa Vulnerabile e continua a brillare finché la condizione non viene rimossa.

## Capacità

### Classe

- **Prestidigitazione:** effetti magici innocui e sottili a piacimento.
- **Strani Schemi:** numero scelto `8`. Quando Laguz ottiene 8 su un Dado Dualità, guadagna 1 Speranza o rimuove 1 Stress. Il numero può cambiare durante un riposo lungo.
- **Non Stavolta:** spendi 3 Speranze per costringere un nemico entro Lontana a ripetere un tiro di attacco o danno.

### Ascendenza

- **Sensi Acuti:** una volta per scena, ottiene Vantaggio a un tiro di Istinto per individuare minacce nascoste o creature in agguato.
- **Anima Gemella:** può evocare il compagno Yamyam Elas e comandarlo con un Tiro di Incantesimo.

### Comunità

- **Erudito:** Vantaggio sui tiri riguardanti storia, cultura o politica di una persona o luogo importante.

### Sottoclasse

- **Preparato:** una carta dominio aggiuntiva dello stesso livello o inferiore.
- **Adepto:** utilizzando un'Esperienza, può marcare Stress anziché spendere Speranza; in tal caso raddoppia il modificatore.

## Compagno: Elas

| Campo | Valore |
|---|---|
| Nome | [[Elas]] |
| Tipo | [[Yamyam]] |
| Forma | Furetto |
| Legame | Frammento dell'anima di Laguz |
| Comando | Tiro di Conoscenza |

Elas è rappresentato in Atlas con un token separato, collegato alla sua [[Elas|scheda dedicata]].

## Inventario

- Torcia
- 20 metri di corda
- Provviste base
- **Pozione di Salute Minore:** elimina `1d4` Punti Ferita
- Grande tomo nel quale Laguz annota gli incantesimi
- Una lettera mai aperta
- Boccetta vuota con le iniziali **MR**, contenente tracce di formaldeide; recuperata durante la prima sessione
- Equipaggiati: [[Rune Shield]] e [[Mage Robes]]

## Tracciamento sessione

| Sessione | HP | Stress | Speranza | Note |
|---|---:|---:|---:|---|
| Inizio campagna | 5/5 | 0/6 | 2/6 | Valori iniziali della scheda |
| Dopo la prima sessione | 5/5 | 0/6 | 5/6 | Dati iniziali registrati nella scheda Atlas; resta da creare e collegare il token |

## Collegamenti

- Background iniziale: [[01 - Mago Wiloi di Nü]]
- Anatomia e tratti: [[Wiloi]]
- Compagno: [[Yamyam]]
- Classe: [[Wizard]]
- Campagna: [[La Notte Eterna]]