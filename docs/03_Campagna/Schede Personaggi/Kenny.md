---
type: Personaggio Giocante
id: kenny
aliases:
  - Kenny della Cenere
statblock: true
atlas-template: laguz-6a9c2e
name: Kenny
image: docs/04_Risorse/Pictures/kenny_token_pic.jpeg
level: 1
campagna: "[[La Notte Eterna]]"
livello: 1
giocante: Da compilare
status: Attivo
provenienza: "[[Cenere di Lanie]]"
ascendenza: "[[Galapa]]"
comunita: "[[Slyborne]]"
classe: "[[Druid]]"
sottoclasse: "[[Custode dei Segreti]]"
tratto_incantatore: Istinto
immagine: "[[../../04_Risorse/Pictures/galapa_la_notte_eterna_pic.jpg]]"
hp: 6
evasion: 10
major_threshold: 8
severe_threshold: 14
stress: 6
hope: 2
hope_max: 6
armor: 2
armor_max: 2
equipped_armor: Mage Robes
armor_feature: "Guscio Galapa: +1 alle soglie"
class: Druid
subclass: Custode dei Segreti
ancestry: Galapa
community: Slyborne
domains: Saggezza, Arcano
casting_trait: Istinto
origin: Cenere di Lanie
player: Da compilare
description: >-
  Galapa Slyborne e Druid del Custode dei Segreti, proveniente dalla Cenere di
  Lanie.
traits:
  agility: -1
  strength: 1
  finesse: 1
  instinct: 2
  presence: 0
  knowledge: 1
experiences:
  - name: Peso delle Parole
    modifier: 2
  - name: Camaleonte
    modifier: 2
weapons:
  - id: dualstaff
    name: Dualstaff
    trait: instinct
    range: Far
    hands: 2
    role: Primary
    attack_roll: "+2"
    damage: 1d6+3
    damage_type: magic
domain_cards: []
feature_uses:
  - id: secret-fire
    name: Segreto del Fuoco
    max: 1
    used: 0
inventory:
  - name: Torcia
  - name: Corda
    quantity: 50 piedi
  - name: Provviste base
  - name: Pozione di Stamina Minore
    quantity: 1
    effect: Rimuove 1d4 Stress
    consumable: true
  - name: Pendaglio nella terra
    purpose: Oggetto di classe
currency: Una manciata d'oro da definire
actions:
  - name: Forma Bestiale
    source: Classe
    cost: 1 Stress
    text: Trasformati in una creatura di rango pari o inferiore; ottieni la sua Evasione e il suo attacco.
  - name: Evoluzione
    source: Classe
    cost: 3 Speranze
    text: Assumi una Forma Bestiale senza Stress e aumenti di +1 un tratto finché resti trasformato.
  - name: Ritrarsi
    source: Ascendenza
    cost: 1 Stress
    text: Entri nel guscio, ottieni resistenza ai danni fisici, Svantaggio sui tiri d'azione e non puoi muoverti.
  - name: Segreto del Fuoco
    source: Sottoclasse
    duration: Una volta per riposo lungo
    text: Entrando in Forma Bestiale, rimuovi 2 Stress oppure ottieni 1 Speranza.
class_features:
  - name: Evoluzione
    text: Spendi 3 Speranze per assumere una Forma Bestiale senza Stress e aumentare un tratto di +1.
  - name: Forma Bestiale
    text: Marca 1 Stress per usare Evasione e attacco di una creatura del rango attuale o inferiore.
  - name: Tocco Selvatico
    text: Puoi creare a piacimento piccoli effetti innocui legati alla natura.
ancestry_features:
  - name: Guscio
    text: Aggiungi la Competenza alle soglie di danno.
  - name: Ritrarsi
    text: Marca 1 Stress per ottenere resistenza ai danni fisici, Svantaggio sui tiri d'azione e immobilità.
community_features:
  - name: Furfante
    text: Hai Vantaggio per negoziare con criminali, smascherare bugie o trovare un luogo sicuro.
subclass_features:
  - name: Segreto del Fuoco
    text: Una volta per riposo lungo, entrando in Forma Bestiale rimuovi 2 Stress oppure ottieni 1 Speranza.
notes: >-
  Confermare il nome completo del personaggio. Le due carte di livello 1 dei
  domini Saggezza e Arcano devono ancora essere selezionate.
session_log:
  - session: Inizio campagna
    hp: 6/6
    stress: 0/6
    hope: 2/6
    text: Valori iniziali trascritti dalla foto.
atlas:
  kind: player-character
  collection: La Notte Eterna C01
  token_image: "docs/04_Risorse/Pictures/galapa_la_notte_eterna_pic.jpg"
  resources:
    hp:
      current: 6
      max: 6
    stress:
      current: 0
      max: 6
    hope:
      current: 2
      max: 6
      starting: 2
    armor:
      current: 2
      max: 2
  defense:
    evasion: 10
    major_threshold: 8
    severe_threshold: 14
  traits:
    agility: -1
    strength: 1
    finesse: 1
    instinct: 2
    presence: 0
    knowledge: 1
  dice:
    duality: 2d12
  range_bands:
    - Melee
    - Very Close
    - Close
    - Far
    - Very Far
  experiences:
    - name: Peso delle Parole
      modifier: 2
    - name: Camaleonte
      modifier: 2
  weapons:
    - id: dualstaff
      name: Dualstaff
      trait: instinct
      range: Far
      hands: 2
      role: Primary
      damage: 1d6+3
      damage_type: magic
      attack_roll: "+2"
  armor:
    id: mage-robes
    name: Mage Robes
    base_thresholds:
      major: 4
      severe: 10
    armor_score: 2
    trait_bonus: instinct
    ancestry_bonus: 1
    level_bonus: 1
    final_thresholds:
      major: 8
      severe: 14
  domain_cards: []
  inventory:
    - name: Torcia
    - name: Corda
      quantity: 50 piedi
    - name: Provviste base
    - name: Pozione di Stamina Minore
      quantity: 1
      effect: Rimuove 1d4 Stress
      consumable: true
    - name: Pendaglio nella terra
      purpose: Oggetto di classe
---

# Kenny

![[../../04_Risorse/Pictures/kenny_pic.jpg]]

Galapa [[Slyborne]], [[Druid]] del circolo del [[Custode dei Segreti]], proveniente dalla [[Cenere di Lanie]].

> [!warning] Nome da confermare
> Nella foto il cognome sembra **Kenny**, mentre la prima parola del nome non è abbastanza leggibile. Sostituirla quando il giocatore conferma la grafia completa.

## Identità

| Campo | Valore |
|---|---|
| Ascendenza | [[Galapa]] |
| Comunità | [[Slyborne]] |
| Classe | [[Druid]] |
| Sottoclasse | [[Custode dei Segreti]] |
| Tratto d'incantesimo | **Istinto** |
| Provenienza | [[Cenere di Lanie]] |
| Livello | 1 |

## Risorse

| Risorsa | Corrente | Massimo |
|---|---:|---:|
| Punti Ferita | 6 | 6 |
| Stress | 0 | 6 |
| Speranza | 2 | 6 |
| Slot Armatura | 2 | 2 |

| Evasione | Soglia Maggiore | Soglia Grave |
|---:|---:|---:|
| 10 | 8 | 14 |

## Tratti

| Agilità | Forza | Astuzia | Istinto | Presenza | Conoscenza |
|---:|---:|---:|---:|---:|---:|
| -1 | +1 | +1 | +2 | 0 | +1 |

## Esperienze

- **Peso delle Parole +2**
- **Camaleonte +2**

## Scheda interattiva Atlas

```atlas-statblock
```

## Attacco principale

### Dualstaff

- **Tiro:** Istinto, `2d12 + 2`
- **Portata:** Lontana
- **Danno:** `1d6 + 3` magico
- **Mani:** 2

## Armatura

### Mage Robes

- **Punteggio di Armatura base:** 2
- **Soglie base:** 4 Maggiore / 10 Grave
- **Incantesimo:** +2 alle soglie per Istinto
- **Guscio Galapa:** +1 alle soglie per Competenza
- **Livello:** +1 a entrambe le soglie
- **Soglie finali:** **8 / 14**

## Carte dominio

La foto non mostra carte dominio selezionate. Kenny ha accesso ai domini [[Saggezza]] e [[Arcano]] e deve scegliere due carte di livello 1 prima della prima sessione.

## Capacità

### Classe

- **Evoluzione:** spendi 3 Speranze per assumere una Forma Bestiale senza marcare Stress. Aumenti di +1 un tratto scelto finché resti trasformato.
- **Forma Bestiale:** marca 1 Stress per trasformarti in una creatura dal rango attuale o inferiore. Ottieni l'Evasione e l'attacco della forma, ma non puoi usare armi o lanciare magie dalle carte dominio.
- **Tocco Selvatico:** puoi creare a piacimento piccoli effetti innocui legati alla natura.

### Ascendenza

- **Guscio:** aggiungi la Competenza alle soglie di danno.
- **Ritrarsi:** marca 1 Stress per ritirarti nel guscio. Ottieni resistenza ai danni fisici, Svantaggio sui tiri d'azione e non puoi muoverti.

### Comunità

- **Furfante:** hai Vantaggio sui tiri per negoziare con criminali, smascherare bugie o trovare un luogo sicuro dove nasconderti.

### Sottoclasse

- **Segreto del Fuoco:** una volta per riposo lungo, quando entri in Forma Bestiale, scegli se rimuovere 2 Stress oppure ottenere 1 Speranza.

## Inventario

- Torcia
- 50 piedi di corda
- Provviste base
- **Pozione di Stamina Minore:** rimuove `1d4` Stress
- **Pendaglio nella terra:** oggetto trovato nel fango e scelto come oggetto di classe
- Una manciata di oro, da definire nel tracciamento

## Tracciamento sessione

| Sessione | HP | Stress | Speranza | Note |
|---|---:|---:|---:|---|
| Inizio campagna | 6/6 | 0/6 | 2/6 | Valori iniziali trascritti dalla foto |

## Collegamenti

- Background iniziale: [[02 - Galapa della Cenere di Lanie]]
- Ascendenza: [[Galapa]]
- Classe: [[Druid]]
- Sottoclasse: [[Custode dei Segreti]]
- Campagna: [[La Notte Eterna]]
