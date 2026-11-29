# Vencord Manager

**Français** · [English](README.en.md)

Vencord Manager installe [Vencord](https://vencord.dev) sur Discord pour Windows et le tient à jour, avec tes plugins personnels, sans taper une seule commande.

**[⬇️ Télécharger Vencord Manager pour Windows](https://github.com/smehk/vencord-manager-downloads/releases/latest/download/VencordManagerSetup.exe)**

Code source (GPL-3.0) : [github.com/smehk/vencord-manager](https://github.com/smehk/vencord-manager).

> Vencord Manager n'est affilié ni à Discord ni à Vencord. Les clients modifiés ne sont pas autorisés par les conditions d'utilisation de Discord : tu les utilises à tes propres risques.

---

## 🟢 Je débute, je veux juste que ça marche

### Ce qu'il te faut

- Un PC sous **Windows 10 ou Windows 11**.
- **Discord installé** sur ton PC (l'application, pas la version navigateur).
- Une connexion Internet.

### Installer

1. Clique sur le lien **Télécharger** tout en haut de cette page.
2. Ouvre le fichier `VencordManagerSetup.exe` que tu viens de télécharger.
3. Si Windows affiche **« Windows a protégé votre ordinateur »** : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**. Ce message apparaît pour toutes les petites applications qui n'ont pas de certificat payant ; il ne veut pas dire que le fichier est dangereux.
4. Clique sur **Suivant** puis **Installer**. Pas besoin d'être administrateur.
5. À la fin, laisse la case **Lancer Vencord Manager** cochée et clique sur **Terminer**.

### Premier lancement

La première fois, Vencord Manager prépare tout tout seul : il installe les outils dont il a besoin (Git, Node.js et pnpm) puis télécharge Vencord. **Ça peut prendre quelques minutes.** Si Windows te demande une autorisation pendant ce temps, accepte-la.

### Mettre Vencord sur Discord

1. Dans Vencord Manager, choisis ta version de Discord (en général **Stable**).
2. Clique sur le gros bouton **Appliquer à Stable**.
3. Discord se ferme puis se relance tout seul, avec Vencord. C'est fini !

Pour activer des plugins : dans Discord, ouvre **Paramètres utilisateur → Vencord → Plugins**.

### Les mises à jour

Tu n'as rien à faire. À chaque ouverture, Vencord Manager vérifie s'il existe une nouvelle version et **te propose de l'installer** : clique sur **Oui**, il se met à jour et redémarre.

### En cas de souci

- **Discord ne s'ouvre plus correctement** : dans Vencord Manager, section **Maintenance**, ouvre **Actions avancées** et clique sur **Retirer Vencord de cette édition**. Discord redevient normal.
- **Une erreur s'affiche** : ferme Vencord Manager, rouvre-le et réessaie. Le message en rouge dans la console indique ce qui bloque.
- **Désinstaller** : Paramètres Windows → **Applications → Applications installées → Vencord Manager → Désinstaller**. Pense d'abord à retirer Vencord de Discord si tu veux un Discord d'origine.

---

## 🔧 Je m'y connais

### Téléchargements

Chaque [version](https://github.com/smehk/vencord-manager-downloads/releases) contient deux fichiers :

| Fichier | Usage |
| --- | --- |
| `VencordManagerSetup.exe` | Installateur (Inno Setup), par utilisateur, sans élévation. Raccourcis, entrée dans « Applications installées », désinstalleur. Installe le runtime WebView2 s'il manque. |
| `VencordManager.exe` | Version portable, un seul fichier. C'est aussi le fichier que l'application télécharge pour se mettre à jour. |

Installation silencieuse : `VencordManagerSetup.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART`.

### Configuration requise

- Windows 10 ou 11, .NET Framework 4.x (inclus dans Windows).
- Microsoft Edge WebView2 (préinstallé sur Windows 11). Il ne sert qu'aux effets animés : sans lui, l'application fonctionne, simplement sans effets.
- Git, Node.js LTS et la version de pnpm épinglée par Vencord. S'ils manquent, ils sont installés au premier lancement : Git et Node.js via **winget**, pnpm via npm.

### Fonctionnement

- Le Manager clone **Vencord officiel** (`Documents\Vencord` par défaut, modifiable), le compile avec `pnpm build`, puis le branche sur Discord avec l'installateur officiel `VencordInstallerCli.exe` (installation « dev » qui pointe vers ta compilation locale).
- Tes plugins personnels vont dans `src/userplugins` du dossier Vencord. Tu peux les importer par glisser-déposer dans l'onglet Plugins.
- Avant chaque mise à jour de Vencord, tes modifications locales sont mises de côté (`git stash`), puis réappliquées.
- Éditions de Discord reconnues : Stable, PTB, Canary et Dev.

### Emplacements

| Quoi | Où |
| --- | --- |
| Application installée | `%LOCALAPPDATA%\Programs\Vencord Manager` |
| Réglages | `%LOCALAPPDATA%\VencordLauncher\preferences.txt` |
| Caches (effets, installateur Vencord) | `%LOCALAPPDATA%\VencordLauncher\` |
| Sources de Vencord | `Documents\Vencord` (par défaut) |

La désinstallation supprime l'application et les caches, mais conserve tes réglages et ton dossier Vencord.

### Mises à jour automatiques

Au démarrage, l'application interroge `releases/latest` de ce dépôt via l'API GitHub. Si la version publiée est plus récente, elle propose de l'installer. Le fichier téléchargé est vérifié (empreinte SHA-256 fournie par GitHub, taille, nom de produit et numéro de version) avant de remplacer l'exécutable, avec retour en arrière en cas d'échec.
