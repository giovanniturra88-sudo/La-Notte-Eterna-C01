---
type: Personaggio Giocante
id: gelik
aliases:
  - Gelik della Criomante
statblock: true
atlas-template: laguz-6a9c2e
name: Gelik
image: docs/04_Risorse/Pictures/gelik_token_pic.png
level: 1
campagna: "[[La Notte Eterna]]"
livello: 1
giocante: Da compilare
status: Attivo
provenienza: "[[Valli dei Giganti]]"
ascendenza: "[[Fauni]]"
comunita: "[[Frostborne]]"
classe: "[[Witch]]"
sottoclasse: "[[Criomante]]"
tratto_incantatore: Istinto
immagine: "[[../../04_Risorse/Pictures/fauno_pic.png]]"
hp: 6
evasion: 10
major_threshold: 7
severe_threshold: 13
stress: 6
hope: 2
hope_max: 6
armor: 3
armor_max: 3
equipped_armor: Mage Robes
armor_feature: Abito da incantatore; Rune Shield +1 Armatura
class: Witch
subclass: Criomante
ancestry: Fauni
community: Frostborne
domains: Saggezza, Terrore
casting_trait: Istinto
origin: Valli dei Giganti
player: Da compilare
description: >-
  Fauno Witch della Criomante, appartenente alla comunità Frostborne delle Valli
  dei Giganti.
traits:
  agility: 0
  strength: -1
  finesse: 0
  instinct: 2
  presence: 1
  knowledge: 1
experiences:
  - name: Mente Lucida
    modifier: 2
  - name: Giant Slayer
    modifier: 2
weapons:
  - id: casting-dagger
    name: Casting Dagger
    trait: instinct
    range: Close
    hands: 1
    role: Primary
    attack_roll: "+2"
    damage: 1d6
    damage_type: magic
    feature: Versatile; in Melee infligge d8 invece di d6
  - id: rune-shield
    name: Rune Shield
    trait: knowledge
    range: Melee
    hands: 1
    role: Secondary
    attack_roll: "+1"
    damage: 1d4
    damage_type: magic
    feature: "+1 Armor Score"
domain_cards: []
feature_uses:
  - id: inner-frost-scene
    name: Gelo Interiore
    max: 1
    used: 0
  - id: inner-frost-rest
    name: Gelo Interiore (dopo un riposo lungo)
    max: 2
    used: 0
inventory:
  - name: Torcia
  - name: Corda
    quantity: 20 metri
  - name: Provviste base
  - name: Pozione di Stamina Minore
    quantity: 1
  - name: Manciata d'oro
currency: Una manciata d'oro
actions:
  - name: Fascino della Strega
    source: Classe
    cost: 3 Speranze
    range: Lontana
    text: Quando Gelik o un alleato fallisce un tiro d'azione, il tiro diventa un successo con Paura.
  - name: Fattura
    source: Classe
    cost: 1 Stress
    range: Lontana
    text: Affliggi fino a un numero di bersagli pari a Istinto; penalità ai danni e alla Difficoltà pari al rango.
  - name: Comunione
    source: Classe
    duration: Una volta per riposo lungo
    roll: 2d6
    text: Contatta un antenato, divinità, spirito o essere ultraterreno.
  - name: Calcio
    source: Ascendenza
    cost: 1 Stress
    damage: 2d6
    text: Dopo un attacco riuscito in Mischia, respingi di una distanza fino a Prossima e aggiungi danni.
  - name: Gelo Interiore
    source: Sottoclasse
    cost: 1 Stress o 1 Speranza
    text: Riduci di una soglia i Punti Ferita da danni da freddo o il prossimo attacco subito.
class_features:
  - name: Fascino della Strega
    text: Spendi 3 Speranze per trasformare un fallimento di Gelik o di un alleato entro Lontana in un successo con Paura.
  - name: Fattura
    text: Marca 1 Stress per affliggere bersagli entro Lontana con una penalità pari al rango.
  - name: Comunione
    text: Una volta per riposo lungo, tira un numero di d6 pari a Istinto per ricevere una visione o impressione rilevante.
ancestry_features:
  - name: Balzo Caprino
    text: Puoi saltare entro Prossima come movimento normale.
  - name: Calcio
    text: Dopo un attacco riuscito in Mischia, marca 1 Stress per respingere il bersaglio o te stesso fino a Prossima e aggiungere 2d6 danni.
community_features:
  - name: Robusto
    text: Quando effettui un riposo, rimuovi 1 Punto Ferita.
subclass_features:
  - name: Gelo Interiore
    text: Una volta per scena riduci di una soglia i danni da freddo. Due volte per riposo lungo puoi spendere 1 Speranza per ridurre di uno i Punti Ferita del prossimo attacco subito.
notes: >-
  Le due carte di livello 1 dei domini Saggezza e Terrore non sono ancora state
  trascritte e vanno selezionate.
session_log:
  - session: Inizio campagna
    hp: 6/6
    stress: 0/6
    hope: 2/6
    text: Valori iniziali trascritti dalla scansione.
atlas:
  kind: player-character
  collection: La Notte Eterna C01
  token_image: "docs/04_Risorse/Pictures/fauno_pic.png"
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
      current: 3
      max: 3
  defense:
    evasion: 10
    major_threshold: 7
    severe_threshold: 13
  traits:
    agility: 0
    strength: -1
    finesse: 0
    instinct: 2
    presence: 1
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
    - name: Mente Lucida
      modifier: 2
    - name: Giant Slayer
      modifier: 2
  weapons:
    - id: casting-dagger
      name: Casting Dagger
      trait: instinct
      range: Close
      hands: 1
      role: Primary
      damage: 1d6
      damage_type: magic
      attack_roll: "+2"
      feature: Versatile; in Melee infligge d8 invece di d6
    - id: rune-shield
      name: Rune Shield
      trait: knowledge
      range: Melee
      hands: 1
      role: Secondary
      damage: 1d4
      damage_type: magic
      attack_roll: "+1"
      feature: "+1 Armor Score"
  armor:
    id: mage-robes
    name: Mage Robes
    base_thresholds:
      major: 4
      severe: 10
    armor_score: 2
    trait_bonus: instinct
    level_bonus: 1
    final_thresholds:
      major: 7
      severe: 13
  domain_cards: []
  inventory:
    - name: Torcia
    - name: Corda
      quantity: 20 metri
    - name: Provviste base
    - name: Pozione di Stamina Minore
      quantity: 1
    - name: Manciata d'oro
---

# Gelik

![[../../04_Risorse/Pictures/faun_player.jpg]]

Fauno [[Witch]] della sottoclasse [[Criomante]], appartenente alla comunità [[Frostborne]] delle [[Valli dei Giganti]].

> [!info] Stato Atlas
> Scheda Atlas nativa: HP, Stress, Speranza, Armatura, Evasione e soglie. Le carte dominio non compaiono nella scansione e restano da selezionare.

## Identità

| Campo | Valore |
|---|---|
| Ascendenza | [[Fauni]] |
| Comunità | [[Frostborne]] |
| Classe | [[Witch]] |
| Sottoclasse | [[Criomante]] |
| Tratto d'incantesimo | **Istinto** |
| Provenienza | [[Valli dei Giganti]] |
| Livello | 1 |

## Risorse

| Risorsa | Corrente | Massimo |
|---|---:|---:|
| Punti Ferita | 6 | 6 |
| Stress | 0 | 6 |
| Speranza | 2 | 6 |
| Slot Armatura | 3 | 3 |

| Evasione | Soglia Maggiore | Soglia Grave |
|---:|---:|---:|
| 10 | 7 | 13 |

## Tratti

| Agilità | Forza | Astuzia | Istinto | Presenza | Conoscenza |
|---:|---:|---:|---:|---:|---:|
| 0 | -1 | 0 | +2 | +1 | +1 |

## Esperienze

- **Giant Slayer +2**
- **Mente Lucida +2**

## Scheda interattiva Atlas

```atlas-statblock
```

## Attacco principale

### Casting Dagger

- **Tiro:** Istinto, `2d12 + 2`
- **Portata:** Vicina
- **Danno:** `1d6` magico
- **Mani:** 1
- **Versatile:** può essere usato anche in Mischia, infliggendo `1d8` magico.

## Arma secondaria

### Rune Shield

- **Tiro:** Conoscenza, `2d12 + 1`
- **Portata:** Mischia
- **Danno:** `1d4` magico
- **Mani:** 1
- **Protettivo:** +1 al Punteggio di Armatura.

## Armatura

### Mage Robes

- **Punteggio di Armatura base:** 2
- **Soglie base:** 4 Maggiore / 10 Grave
- **Incantesimo:** aggiunge Istinto (+2)
- **Livello:** aggiunge +1 a entrambe le soglie
- **Soglie finali:** **7 / 13**
- **Rune Shield:** +1 slot Armatura, per un totale di **3**

## Carte dominio

La scansione non riporta le due carte scelte. Gelik ha accesso ai domini [[Saggezza]] e [[Terrore]] e deve selezionare due carte di livello 1.

## Capacità

### Classe

- **Fascino della Strega:** spendi 3 Speranze quando Gelik o un alleato entro Lontana fallisce un tiro d'azione; il tiro diventa un successo con Paura.
- **Fattura:** marca 1 Stress per affliggere un bersaglio entro Lontana. Il bersaglio subisce una penalità ai danni e alla Difficoltà pari al rango; il numero massimo di bersagli è pari al tratto da Incantatore.
- **Comunione:** una volta per riposo lungo, durante un momento di calma, puoi contattare un antenato, una divinità, uno spirito o un essere ultraterreno. Tira un numero di d6 pari a Istinto e scegli un risultato per ottenere sapori, sensazioni, suoni, visioni o una scena rilevante.

### Ascendenza

- **Balzo Caprino:** può saltare entro portata Ravvicinata come movimento normale, superando agevolmente ostacoli, brecce o barriere.
- **Calcio:** dopo un attacco riuscito in Mischia, può marcare 1 Stress per respingere sé stesso o il bersaglio fino a Prossima e aggiungere `2d6` danni.

### Comunità

- **Robusto:** quando effettua un riposo, rimuove 1 Punto Ferita.

### Sottoclasse

- **Gelo Interiore:** una volta per scena, contro danni da freddo può marcare 1 Stress per ridurre di una soglia i Punti Ferita segnati. Due volte per riposo lungo può spendere 1 Speranza per ridurre di uno i Punti Ferita del prossimo attacco subito nella scena.

## Inventario

- Torcia
- 20 metri di corda
- Provviste base
- Pozione di Stamina Minore
- Manciata d'oro

## Tracciamento sessione

| Sessione | HP | Stress | Speranza | Note |
|---|---:|---:|---:|---|
| Inizio campagna | 6/6 | 0/6 | 2/6 | Valori iniziali trascritti dalla scansione |

## Collegamenti

- Background iniziale: [[03 - Fauno Criomante delle Valli dei Giganti]]
- Ascendenza: [[Fauni]]
- Classe: [[Witch]]
- Sottoclasse: [[Criomante]]
- Campagna: [[La Notte Eterna]]
