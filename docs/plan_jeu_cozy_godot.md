# Plan complet de production — Jeu mobile 2D pixel art cozy (Godot 4.x)

## 1) GAME DESIGN DOCUMENT (GDD)

## 1.1 Noms du jeu (5 propositions)
1. **Brise de Lucioles**
2. **Pixel Haven Village**
3. **CréaCocoon**
4. **Meadow Mates**
5. **Îlot Mignon**

## 1.2 Pitch
- **Pitch 1 phrase :**
  Un jeu mobile cozy top-down où tu développes un village vivant, collectionnes des créatures adorables et personnalises ton monde en sessions courtes.

- **Pitch 1 paragraphe :**
  Le joueur arrive sur une petite clairière abandonnée et la transforme progressivement en village chaleureux. En explorant des zones proches, il récolte des ressources, fabrique des décorations, attire des PNJ et accueille des créatures qui ont leurs préférences de biome et d’objets. Sans combat ni pression, l’expérience repose sur des micro-objectifs satisfaisants, des interactions mignonnes et une progression lente mais gratifiante, pensée pour des sessions de 2 à 5 minutes.

## 1.3 Core Loop (2–5 min)
1. Ouvrir le jeu → récupérer récompenses légères (visiteurs, ressources passives).
2. Explorer une zone proche (30–60 sec).
3. Récolter 2–4 ressources.
4. Poser/placer 1 décoration ou améliorer 1 bâtiment.
5. Déclencher l’arrivée d’un PNJ/créature ou compléter une mini-quête.
6. Quitter avec un objectif clair pour la prochaine session.

## 1.4 Progression joueur
- **Meta progression (jours/semaine) :**
  - Niveau de village (1→20)
  - Déblocage de zones (prairie, rivière, forêt, colline)
  - Catalogue de créatures
  - Catalogue décoratif
- **Progression session (minutes) :**
  - Récoltes ponctuelles
  - Mini objectifs quotidiens (3 tâches max)
  - Bonus de confort (vitesse de récolte, stockage)
- **Progression émotionnelle :**
  - Créatures favorites
  - PNJ récurrents avec dialogues courts
  - Personnalisation du village “à soi”

## 1.5 Systèmes principaux

### Exploration
- Carte découpée en mini-zones connectées.
- Brouillard léger au départ; nouvelles zones via niveau village.
- Points d’intérêt interactifs visibles (arbres, minerais, étang).

### Ressources
- Ressources de base : bois, pierre, fibres, fleurs, fruits.
- Ressources rares (faible taux) : cristaux doux, graines rares.
- Respawn simple en timers (offline inclus).

### Construction / Décoration
- Objets décoratifs + structures utilitaires (atelier, entrepôt, lanterne, banc).
- Grille de placement simple (snap cellulaire).
- Bonus de “confort” de zone qui influence attraction PNJ/créatures.

### PNJ
- PNJ visiteurs avec routine simple (matin/soir).
- Quêtes ultra-courtes : “apporter 3 bois”, “placer 1 fleur”.
- Relations à 3 paliers : Rencontre → Habitué → Ami.

### Créatures (simplifiées)
- Créatures non combattantes, collectionnables.
- Conditions d’apparition lisibles (ex : 2 fleurs bleues + étang).
- Interactions : caresser, nourrir, photo (cosmétique/social).

## 1.6 Direction artistique (pixel cozy)
- **Résolution cible :** base 320x180 (upscale x3/x4).
- **Palette :** tons pastel, contrastes doux, ombres peu marquées.
- **Animation :** idle vivants (2–4 frames), bounce subtil, particules légères.
- **UI :** gros pictos, bordures nettes, lisibilité > détail.
- **Audio :** boucles ambient courtes, SFX feutrés.

## 1.7 UX mobile (obligatoire)
- Contrôle principal “tap to move” + auto interaction proche.
- Boutons minimum 64 px logiques.
- HUD réduit : inventaire rapide, énergie soft (optionnelle), quêtes.
- Feedback immédiat (vibration légère, son court, pop-up clair).
- Une action = 1 geste; pas de sous-menus profonds.

---

## 2) ARCHITECTURE GODOT (scènes + nodes)

## 2.1 Arborescence des scènes
- `Main.tscn` (bootstrap global)
- `World.tscn` (carte active + simulation)
- `Player.tscn`
- `NPC.tscn`
- `Creature.tscn`
- `Building.tscn`
- `UI.tscn`

## 2.2 Détail des nodes (propre et scalable)

### `Main.tscn`
- `Main` (Node)
  - `GameManager` (Node, script)
  - `SaveManager` (Node, script)
  - `AudioManager` (Node, script)
  - `World` (instance `World.tscn`)
  - `UI` (instance `UI.tscn`)

**Rôle :** point d’entrée, persistance, orchestration haut niveau.

### `World.tscn`
- `World` (Node2D)
  - `TileMapGround` (TileMap)
  - `TileMapProps` (TileMap)
  - `NavigationRegion2D`
  - `Interactables` (Node2D)
  - `Buildings` (Node2D)
  - `NPCs` (Node2D)
  - `Creatures` (Node2D)
  - `PlayerSpawn` (Marker2D)
  - `Player` (instance `Player.tscn`)
  - `WorldController` (Node, script)

**Rôle :** simulation locale, spawn/despawn, états de map.

### `Player.tscn`
- `Player` (CharacterBody2D)
  - `Sprite2D`
  - `AnimationPlayer`
  - `CollisionShape2D`
  - `InteractionArea` (Area2D)
  - `Camera2D`
  - `PlayerController` (Node, script)

### `NPC.tscn`
- `NPC` (CharacterBody2D)
  - `Sprite2D`
  - `AnimationPlayer`
  - `CollisionShape2D`
  - `InteractionArea` (Area2D)
  - `NPCBrain` (Node, script)

### `Creature.tscn`
- `Creature` (CharacterBody2D)
  - `Sprite2D`
  - `AnimationPlayer`
  - `CollisionShape2D`
  - `StateMachine` (Node)
  - `CreatureBehavior` (Node, script)

### `Building.tscn`
- `Building` (Node2D)
  - `Sprite2D`
  - `CollisionShape2D` (StaticBody2D parent si nécessaire)
  - `InteractionArea` (Area2D)
  - `BuildingLogic` (Node, script)

### `UI.tscn`
- `UIRoot` (CanvasLayer)
  - `TopBar` (Control)
  - `QuickInventory` (Control)
  - `QuestPanel` (Control)
  - `BuildPanel` (Control)
  - `CreatureBookPanel` (Control)
  - `DialogPanel` (Control)
  - `ToastPanel` (Control)
  - `UIController` (Node, script)

## 2.3 Qui instancie quoi
- `Main` instancie `World` + `UI`.
- `WorldController` instancie `NPC`, `Creature`, `Building` selon données de sauvegarde + conditions.
- `UIController` n’instancie pas le gameplay; il écoute les événements (`SignalBus`) et demande des actions via managers.

## 2.4 Gestion des signaux (événementiel)
Créer un autoload `SignalBus.gd` pour découpler.
- Exemples de signaux :
  - `resource_collected(type, amount)`
  - `building_placed(building_id, cell)`
  - `creature_discovered(creature_id)`
  - `quest_completed(quest_id)`
  - `inventory_changed()`

**Principe clean code :**
- Scènes gameplay émettent, managers consomment.
- UI réagit aux événements, ne contient pas de logique métier.

## 2.5 Séparation logique
- **Données**: `Resources/` (Resource Godot sérialisées)
- **Runtime**: managers + controllers
- **Vue**: scènes + UI
- **Sauvegarde**: JSON local versionné (`save_version`)

---

## 3) SYSTÈMES DE JEU

## 3.1 Déplacement mobile touch
- Tap sur sol → calcul destination.
- `PlayerController` applique vélocité vers target.
- Si interactable proche, auto-interaction contextuelle.
- Anti-erreur mobile: tolérance de hitbox + annulation par second tap.

## 3.2 Système de récolte
- Nœuds récoltables avec : type, quantité, cooldown, VFX.
- Interaction = animation courte + ajout inventaire.
- Respawn piloté par timer global + simulation offline simplifiée.

## 3.3 Inventaire
- Inventaire stackable (slot-based simple).
- Capacité limitée au départ, améliorable.
- Tri auto par rareté/type.
- Quickbar 4 slots pour actions rapides.

## 3.4 Placement d’objets
- Mode Build activé via bouton.
- Ghost preview vert/rouge selon validité.
- Vérifications : cellule libre, terrain compatible, budget ressources.
- Confirmation en 1 tap.

## 3.5 PNJ (routines simples)
- États : `Idle`, `Wander`, `VisitSpot`, `Talk`, `Leave`.
- Chaque PNJ a 1 “préférence” (fleurs, bois, eau).
- Quêtes générées depuis templates courts.
- Dialogue condensé (1–3 bulles max).

## 3.6 Créatures (spawn, collection, interaction)

### Spawn
- Table de spawn par biome + plage horaire + confort requis.
- Limite d’instances simultanées pour performance.

### Collection
- Entrée dans “Creature Book” dès première rencontre.
- Capture simplifiée non violente: “approche + appât” (1 tap si condition ok).

### Interaction
- Actions : nourrir, caresser, observer.
- Interactions donnent affection + chance de drop cosmétique.

---

## 4) STRUCTURE DE CODE

## 4.1 Organisation des dossiers
```text
res://
  scenes/
    main/Main.tscn
    world/World.tscn
    actors/Player.tscn
    actors/NPC.tscn
    actors/Creature.tscn
    buildings/Building.tscn
    ui/UI.tscn
  scripts/
    autoload/
      game_manager.gd
      save_manager.gd
      signal_bus.gd
      economy_manager.gd
    controllers/
      world_controller.gd
      player_controller.gd
      ui_controller.gd
    systems/
      inventory_system.gd
      build_system.gd
      creature_system.gd
      npc_system.gd
      gather_system.gd
    data/
      item_db.gd
      creature_db.gd
      building_db.gd
  resources/
    items/
    creatures/
    buildings/
    quests/
  ui/
    themes/
    sprites/
  art/
    tilesets/
    characters/
    creatures/
  audio/
    music/
    sfx/
  save/
    (fichier runtime)
```

## 4.2 Scripts principaux (responsabilités)
- `game_manager.gd`: état global, progression village, journée.
- `save_manager.gd`: save/load versionné, migration simple.
- `world_controller.gd`: init monde, spawn dynamique, cycle court.
- `player_controller.gd`: input touch, mouvement, interactions.
- `inventory_system.gd`: ajout/retrait/stack/capacité.
- `build_system.gd`: validation et placement.
- `creature_system.gd`: règles de spawn + collection.
- `npc_system.gd`: routines + quêtes mini.

## 4.3 Exemples de classes GDScript (simples)

### `item_data.gd`
- `class_name ItemData extends Resource`
- Champs: `id`, `display_name`, `icon`, `stack_max`, `category`.

### `inventory_slot.gd`
- `class_name InventorySlot extends RefCounted`
- Champs: `item_id`, `amount`.

### `creature_data.gd`
- `class_name CreatureData extends Resource`
- Champs: `id`, `biome`, `spawn_weight`, `likes_tags`.

### `building_data.gd`
- `class_name BuildingData extends Resource`
- Champs: `id`, `size`, `cost`, `comfort_score`.

**Règles de code :**
- Fonctions courtes, noms explicites, dépendances inversées via signaux.
- Pas d’accès direct UI ↔ logique métier sans manager.

---

## 5) ROADMAP DE DEV

## V1 — MVP (1 semaine, jouable)
**Objectif:** boucle complète minimale.
- Map unique + déplacement touch.
- Récolte de 3 ressources.
- Inventaire simple.
- Placement de 5 décorations.
- 2 PNJ basiques + 3 mini-quêtes.
- 5 créatures (spawn + collection simple).
- Save/load local.
- UI essentielle (top bar, build, inventaire, quêtes).

**Definition of Done V1 :**
- Session 2–5 min fonctionnelle.
- Aucun blocage critique.
- 30 FPS stable sur appareil low-end cible.

## V2 — Vertical Slice enrichie
- 2 nouvelles zones.
- 15 créatures total + Creature Book.
- Atelier/craft léger.
- Progression village (niveaux + unlock zones).
- Événements journaliers simples.
- Tutoriel guidé 60 secondes.

## V3 — Release Candidate
- 4 zones total + météo légère.
- 30+ créatures.
- 12+ PNJ avec affinité.
- Économie équilibrée + analytics.
- Boutique cosmétique soft launch.
- Optimisation finale (CPU/GPU/mémoire).

---

## 6) MONÉTISATION (mobile-friendly, non bloquante)

## Modèle
- **Free-to-play** sans paywall de progression.
- Monétisation sur confort/cosmétique.

## Offres
1. **Cosmétiques village** (skins bâtiments, thèmes saisonniers).
2. **Pass déco mensuel** (objets exclusifs visuels).
3. **Pack starter optionnel** (ressources modérées, non obligatoires).
4. **Ads récompensées** limitées (x2 récolte ponctuelle, ticket appât).

## Garde-fous éthiques
- Pas d’énergie punitive bloquante.
- Pas de créatures “pay-only”.
- Taux de progression normal viable 100% free.

---

## 7) BONUS — Addictivité saine, différenciation, viralité

## 7.1 Addictivité saine
- Objectifs quotidiens ultra-courts (3 max).
- “Surprise douce” à chaque connexion (visiteur, cadeau).
- Collection visible (album + silhouettes manquantes).
- Milestones fréquents (toutes les 3–5 actions).

## 7.2 Différenciation
- Créatures influencent réellement l’ambiance (sons, particules, micro-animations environnementales).
- Village “vivant” : PNJ et créatures interagissent entre eux.
- Focus “cozy dynamique” plutôt que farming intensif.

## 7.3 Features virales mobile
- Carte postale automatique (screenshot + sticker créature du jour).
- Partage de “codes village” (layout déco importable).
- Défi hebdo non compétitif: “thème déco forêt”, vote social léger.
- Échanges asynchrones de cadeaux entre amis (sans P2W).

---

## KPIs de validation (production)
- Rétention D1 > 35%
- Rétention D7 > 12%
- Session moyenne 3–6 min
- Crash-free sessions > 99.3%
- Temps chargement initial < 8 sec (milieu de gamme Android)

## Risques & mitigation
- **Risque:** boucle trop lente → **Action:** augmenter micro-récompenses précoces.
- **Risque:** UI surcharge mobile → **Action:** réduire à 1 couche d’action principale.
- **Risque:** perf sur low-end → **Action:** limiter entités actives, atlas textures, culling simple.

## Check-list de démarrage immédiat
1. Créer projet Godot 4.x + dossiers standard.
2. Implémenter `Main`, `World`, `Player`, `UI` skeleton.
3. Ajouter déplacement touch + récolte.
4. Brancher inventaire + save/load.
5. Ajouter build mode + validation grille.
6. Ajouter 1 PNJ routine + 1 créature spawn.
7. Tester sur Android device réel (profilage).
