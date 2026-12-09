# Aurelis Resource Pack 1.2.0 — direction artistique en validation

Ce document prépare la refonte graphique de la boutique Aurelis. Les choix ci-dessous sont des propositions visuelles, pas encore des textures de production.

## Règles de conception

- Pixel art cohérent avec les objets Minecraft et lisible dans une case d'inventaire.
- Silhouette propre à chaque objet : pas de médaillon circulaire générique derrière les armes.
- Contraste et détails visibles à petite taille ; limiter les halos qui masquent la forme.
- Cohérence des palettes entre objet tenu, icône GUI et équipement porté.
- Java 26.3 et Bedrock/Geyser sont construits séparément.
- Le pack boutique doit être fusionné avec le pack principal Aurelis avant publication ; ne jamais remplacer le pack principal par le pack boutique seul.
- Les bonus et enchantements affichés dans les maquettes sont indicatifs. Les règles de gameplay restent celles du plugin : aucun avantage de combat PvP.

## Première série proposée pour validation

| ID de travail | Nom | Direction visuelle |
|---|---|---|
| `aurora_blade` | Lame de l'Aurore | Or ivoire, garde solaire, cristal doré |
| `ember_blade` | Sabre des Braises | Acier sombre, fissures incandescentes rouge/orange |
| `frost_blade` | Lame du Givre | Cristal cyan, arêtes glacées, lueur froide |
| `twilight_blade` | Lame du Crépuscule | Violet profond, argent, cristal améthyste |

## Armures proposées

- Aube : plaques ivoire et or, silhouette royale, détails solaires.
- Crépuscule : plaques violet profond et argent, silhouette plus anguleuse.
- Cryo-Royal : bleu glacier et argent, à considérer comme variante ou future collection.

## Éléments requis avant production

1. Validation ou retours du propriétaire sur la planche de maquettes.
2. ZIP source du pack principal actuellement distribué par Aurelis (textures du spawn incluses).
3. Validation des dimensions et formats des textures Java 26.3 et Bedrock.
4. Construction du pack fusionné, contrôle des chemins/modèles, puis tests Java et Bedrock.
5. Publication d'une nouvelle release et mise à jour URL + SHA-1 dans AurelisPackBridge après validation.

Aucun fichier de pack définitif ni changement de distribution ne doit être publié avant les étapes ci-dessus.
