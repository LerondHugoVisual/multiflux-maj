# Multiflux — téléchargements et mises à jour

Ce dépôt contient uniquement les versions publiées de Multiflux (pas de code source).
L'application y vérifie automatiquement l'existence d'une nouvelle version.

## Télécharger la dernière version
👉 **[Page de la dernière version](../../releases/latest)**

| Fichier | Pour |
|---|---|
| `Multiflux-Setup-x.y.z.exe` | Windows — installateur, **mises à jour automatiques** |
| `Multiflux-x.y.z-portable.exe` | Windows — sans installation (pas de mise à jour automatique) |
| `Multiflux-x.y.z-universal.dmg` | macOS (Intel et Apple Silicon) |
| `Multiflux-extension.zip` | Extension pour Dia, Chrome, Edge, Brave… |

## Premier lancement
- **Windows** : si SmartScreen s'affiche → « Informations complémentaires » → « Exécuter quand même ».
- **macOS** : clic droit sur l'application → « Ouvrir ». Si macOS la dit « endommagée » :
  `xattr -cr /Applications/Multiflux.app` dans le Terminal.

## Mettre à jour
Dans Multiflux : **Réglages → Mises à jour → Mettre à jour**. L'application télécharge la nouvelle
version, redémarre et reprend les téléchargements en cours.

> Les fichiers de ce dépôt sont publiés automatiquement par les GitHub Actions du dépôt `multiflux`.
