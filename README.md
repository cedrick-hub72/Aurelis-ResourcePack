# Aurelis Resource Pack

Ressources graphiques officielles pour le serveur Minecraft Aurelis.

Ce dépôt héberge les packs de ressources distribués aux joueurs. Le code source d’AurelisBoutique reste dans son dépôt privé dédié.

## Java
Pack de ressources Java en cours de refonte pour AurelisBoutique 1.2.0.

### Première arme 3D (alpha)

- `aurora_blade` — Lame de l’Aurore : modèle volumétrique v3 composé de 20 éléments connectés (lame affinée, pointe par paliers, garde continue, poignée et pommeau).
- Projet Blockbench éditable : `blockbench/AuroraBlade-3D.bbmodel` (UV en coordonnées pixel 64×64).
- Export Java : `assets/aurelis/models/item/aurora_blade.json`.
- Texture pixel art : `assets/aurelis/textures/item/aurora_blade.png`.

Le modèle 3D remplace la texture 2D précédente uniquement dans cette branche de travail. Il doit être ouvert dans Blockbench puis testé dans Minecraft Java 26.3 avant toute fusion ou publication.

### Premiers skins alpha ajoutés

Quatre textures PNG 64×64 transparentes et leurs définitions de modèles sont disponibles sur la branche `refonte/skins-aurelis-v1.2.0` :

- `aurora_blade` — Lame de l’Aurore (ivoire et or)
- `ember_blade` — Sabre des Braises (acier sombre et rouge incandescent)
- `frost_blade` — Lame du Givre (cristal cyan)
- `twilight_reaper` — Faucheuse du Crépuscule (améthyste et argent)

Les fichiers sont placés sous `assets/aurelis/` et prêts à être fusionnés dans le pack Java principal après validation en jeu. Cette branche n’est pas encore publiée comme pack serveur.

## Bedrock
Pack Bedrock et correspondances Geyser hébergés séparément sur le serveur.