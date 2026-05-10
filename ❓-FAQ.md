# FAQ — Questions fréquentes

---

## Installation

**Q : Le mod démarre mais les enchantements n'apparaissent pas dans la table ?**
R : Les nouveaux enchantements s'affichent correctement dans la table d'enchantement.
Si tu ne les vois pas, génère un nouveau monde ou assure-toi que le mod est bien chargé (vérifie les logs).

**Q : Le mod fonctionne-t-il sans Fabric API ?**
R : Non. Fabric API est une dépendance obligatoire. Sans elle, le jeu ne démarrera pas.

**Q : Est-ce que le mod fonctionne en 1.21 ?**
R : La version actuelle cible Minecraft 1.20.4.
Une mise à jour vers 1.21 est prévue. Suis les releases sur Modrinth pour être notifié.

---

## Enchantements

**Q : Comment obtenir les enchantements Trésor (Exécution, Guidage, etc.) ?**
R : Les enchantements marqués ✨ *Trésor* ne peuvent pas apparaître via la table d'enchantement classique.
Ils s'obtiennent via :
- Échange avec un **libraire** au niveau Maître
- Coffres de **structures** (forteresse, manoir, temple)
- Pêche (faible chance)

**Q : Puis-je combiner un enchantement UltraEnchants avec des enchantements vanilla sur une enclume ?**
R : Oui, la plupart sont combinables librement. Certains sont incompatibles par design (voir la page Configuration pour la liste complète).

**Q : Lifesteal et Vampirisme sont-ils cumulables ?**
R : Non. Ces deux enchantements sont incompatibles entre eux.

**Q : Le Dash fonctionne-t-il dans l'eau ou dans les airs ?**
R : Le Dash fonctionne partout où le joueur peut se déplacer, y compris dans l'eau et dans les airs.

**Q : Veinminer casse-t-il les blocs même si on n'a pas les outils adaptés ?**
R : Veinminer respecte la dureté des blocs. Si ton outil ne peut pas casser un bloc normalement, Veinminer ne le cassera pas non plus.

**Q : Soulbound (Lié à l'Âme) fonctionne-t-il avec la règle keepInventory activée ?**
R : Oui, mais il devient redondant. keepInventory conserve déjà tout l'inventaire.

---

## Compatibilité

**Q : UltraEnchants est-il compatible avec les serveurs ?**
R : Oui. Le mod doit être installé uniquement côté **serveur**. Les clients peuvent se connecter sans avoir le mod.

**Q : Est-il compatible avec Sodium et Iris ?**
R : Oui, aucun conflit connu avec Sodium, Iris ou Lithium.

**Q : Le mod est-il compatible avec des modpacks RPG ?**
R : Généralement oui. En cas de conflit, consulte les logs de démarrage pour identifier le mod en cause.

---

## Bugs & Support

**Q : J'ai trouvé un bug, où le signaler ?**
R : Ouvre une issue sur la page GitHub du projet en décrivant :
- La version du mod et de Minecraft
- Les étapes pour reproduire le bug
- Un extrait des logs si le jeu plante

**Q : Le jeu plante au démarrage avec UltraEnchants installé, que faire ?**
R : Vérifie que :
1. Tu utilises Minecraft 1.20.4 avec Fabric Loader ≥ 0.15.9
2. Fabric API est présent dans le dossier `mods/`
3. Aucun autre mod ne crée un conflit (teste en désactivant les autres mods un par un)