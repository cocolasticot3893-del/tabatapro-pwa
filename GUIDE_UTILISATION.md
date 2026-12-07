# Guide d'utilisation — Tabata Pro

## 1. Rôle de l'application
**Tabata Pro** est une PWA (application web progressive) autonome et 100 % hors-ligne dédiée au chronométrage d'intervalles haute précision : Tabata classiques, protocoles d'endurance/force (Rønnestad 30/15, kBox4 Flywheel, Hypoxie Intermittente, RMT POWERbreathe), rampes progressives, pyramides et séances multi-blocs.

## 2. Démarrage rapide
1. Ouvrez l'onglet **Séances** (barre de navigation inférieure).
2. Utilisez le bloc **Minuteur Rapide** (`Effort`, `Repos`, `Séries`) puis appuyez sur **Lancer maintenant** pour démarrer immédiatement.
3. Ou choisissez directement l'un des **15 modèles prédéfinis** ou l'une de **vos séances enregistrées**.

## 3. Fonctionnalités & Créateur avancé (onglet *Créer*)
Trois modes de construction avec **aperçu temps réel** (durée totale, nombre d'intervalles, histogramme et ruban des phases) :
- **Tabata Classique** : réglage par paliers de `Préparation`, `Effort`, `Repos`, `Séries`, `Cycles`, `Repos inter-cycles` et `Retour au calme` (appui sur la valeur possible pour saisie directe).
- **Rampe / Pyramide** : définition de l'`Effort initial`, `Incrément Effort` (+/-), `Repos initial`, `Incrément Repos` (+/-), nombre de `Paliers`, option **Mode Pyramide (Aller-Retour)** et **Doubler le palier sommet**.
- **Multi-Blocs** : assemblage libre de `+ Bloc Intervalles` (avec incréments possibles) et `+ Pause / Bloc Simple`, réorganisables, duplicables ou supprimables.

Enregistrez vos créations (`💾 Enregistrer`) dans le stockage local (`tabata_pro_custom_v2`) ou lancez-les directement (`▶ Lancer`).

## 4. Lecteur plein écran
- Jauge circulaire SVG haute précision (`requestAnimationFrame` + `performance.now()`).
- Code couleur par phase (`PRÉPARATION`, `EFFORT`, `REPOS`, `PAUSE`, `RETOUR AU CALME`), carte **À suivre** et barre de progression globale.
- Contrôles : **⏮ Préc.**, **⏸ Pause / ▶ Reprendre**, **Suiv. ⏭**.
- **Verrouillage tactile** (icône cadenas en haut à droite) : active un bouclier anti-fausses touches ; maintenir **0,8 s** ou **double-taper** pour déverrouiller.

## 5. Réglages, PWA & Sauvegarde (onglet *Réglages*)
- **Audio & Guidage** : signaux sonores Web Audio, décompte 3-2-1, annonces vocales en français (`speechSynthesis`), vibrations haptiques et maintien de l'écran allumé (**Wake Lock API**). Bouton **🔊 Tester le son et la voix** disponible.
- **Installation PWA** : ajout sur l'écran d'accueil Android (Chrome) ou iOS (Safari) pour un usage plein écran hors-ligne.
- **Sauvegarde & Transfert** : **📤 Exporter JSON** (`tabata-pro-backup-AAAA-MM-JJ.json`) et **📥 Importer JSON** pour transférer vos séances personnalisées.

## 6. Astuces & Assistant IA intégré
- Cliquez sur **❓ Aide** (en bas à droite) pour ouvrir le manuel interactif et poser une question rapide sur le fonctionnement.
- Cliquez sur **✨ Gemini** pour ouvrir le tiroir de chat (configurez votre clé API Gemini via `🔑 Clé API`, stockée uniquement en `localStorage`, avec dictée vocale `fr-FR` et sélection/fallback automatique de modèle).
