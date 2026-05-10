# Installation

## Prérequis

Avant d'installer UltraEnchants, assure-toi d'avoir :

- **Minecraft** 1.20.4 (Java Edition)
- **Fabric Loader** ≥ 0.15.9 → https://fabricmc.net/use/installer/
- **Fabric API** 0.96.11+1.20.4 → https://modrinth.com/mod/fabric-api
- **Java** 17 ou supérieur

---

## Installation rapide

### 1. Installe Fabric

Télécharge et lance l'installateur Fabric depuis https://fabricmc.net/use/installer/
Sélectionne la version **1.20.4** et clique sur **Installer**.

### 2. Installe Fabric API

Télécharge Fabric API depuis Modrinth et place le fichier `.jar` dans ton dossier `mods`.

### 3. Installe UltraEnchants

Télécharge `ultraenchants-1.0.0.jar` depuis la page Modrinth et place-le dans ton dossier `mods`.

### Où se trouve le dossier mods ?

| Système | Chemin |
|---|---|
| Windows | `%APPDATA%\.minecraft\mods\` |
| Linux | `~/.minecraft/mods/` |
| macOS | `~/Library/Application Support/minecraft/mods/` |

### 4. Lance le jeu

Lance Minecraft avec le profil **Fabric 1.20.4**. Tu devrais voir UltraEnchants dans la liste des mods (via ModMenu si installé).

---

## Installation sur un serveur

1. Place `ultraenchants-1.0.0.jar` et `fabric-api.jar` dans le dossier `mods/` de ton serveur Fabric.
2. Les joueurs connectés n'ont **pas besoin** du mod côté client — tous les effets sont gérés côté serveur.
3. Redémarre le serveur.

---

## Problèmes courants

**Le mod n'apparaît pas dans le jeu**
→ Vérifie que tu utilises bien le profil Fabric au lancement, pas Vanilla.

**Erreur au démarrage**
→ Assure-toi que Fabric API est bien présent dans le dossier `mods/`.

**Version incompatible**
→ UltraEnchants 1.0.0 est uniquement compatible avec Minecraft 1.20.4.