# NIP Enterprise - Releases

Application de gestion des Notes d'Information Préalable (NIP) pour infrastructures ferroviaires SNCF/ENEDIS.

## 📦 Installation

### Télécharger la dernière version

➡️ **[Télécharger NIP Enterprise](https://github.com/DarkWayne00/NIP-Enterprise-Releases/releases/latest)**

1. Téléchargez `NIP-Enterprise-Setup-X.X.X.exe`
2. Exécutez l'installateur
3. Suivez les instructions à l'écran
4. L'application se lance automatiquement

### Configuration requise

- **OS** : Windows 10 ou supérieur (64-bit)
- **RAM** : 4 GB minimum, 8 GB recommandé
- **Disque** : 500 MB d'espace libre
- **Connexion** : Internet requis pour l'auto-updater

## 🔄 Mises à jour automatiques

NIP Enterprise vérifie automatiquement les nouvelles versions au démarrage.

Lorsqu'une mise à jour est disponible :
1. Une notification s'affiche
2. Cliquez sur "Télécharger" pour installer
3. L'application redémarre avec la nouvelle version

Vous pouvez aussi vérifier manuellement : **Menu → Aide → Vérifier les mises à jour**

## 📋 Notes de version

### v3.0.1 (2025-12-25)

#### Nouveautés
- ✨ Auto-updater intégré avec GitHub Releases
- 🎨 Nouveau logo NIP hexagonal professionnel
- 🔒 Architecture sécurisée (code source privé, releases publiques)

#### Améliorations
- Icônes Windows natives optimisées
- Configuration simplifiée de l'updater
- Publication automatisée des releases

#### Technique
- Electron avec auto-updater
- Inno Setup pour l'installateur Windows
- Distribution via GitHub Releases public

## 🏗️ Architecture

Ce repository contient **uniquement les releases binaires** (installers).

Le code source est hébergé dans un repository privé :
- **Code source** : `DarkWayne00/APP-NIP` (privé 🔒)
- **Releases** : `DarkWayne00/NIP-Enterprise-Releases` (public 📦)

Cela garantit :
- ✅ Sécurité du code source
- ✅ Accessibilité des mises à jour
- ✅ Protection des credentials et données sensibles

## 🆘 Support

### Problèmes connus

**L'auto-updater ne fonctionne pas**
- Vérifiez votre connexion internet
- Vérifiez que GitHub n'est pas bloqué par votre pare-feu
- Téléchargez manuellement depuis [Releases](https://github.com/DarkWayne00/NIP-Enterprise-Releases/releases)

**L'installation échoue**
- Exécutez l'installateur en tant qu'administrateur
- Désactivez temporairement l'antivirus
- Assurez-vous d'avoir les droits d'installation

### Obtenir de l'aide

Pour toute question ou problème :
- Ouvrez une [Issue](https://github.com/DarkWayne00/NIP-Enterprise-Releases/issues)
- Contactez le support technique

## 📄 Licence

MIT License - Voir LICENSE pour plus de détails.

---

🤖 Build automatique avec GitHub Actions
