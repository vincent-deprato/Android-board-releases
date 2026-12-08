# Family Hub — Releases Android

Ce dépôt contient les **versions installables de Family Hub** et les manifestes utilisés par le mécanisme de mise à jour intégré à l'application.

Le code source et la documentation de développement se trouvent dans le dépôt principal :  
[vincent-deprato/Android-board](https://github.com/vincent-deprato/Android-board).

## Canaux de distribution

| Canal | Version publiée | Build Android | Manifeste | APK |
|---|---:|---:|---|---|
| **Stable** | **0.9.7** | **36** | [latest.json](latest.json) | [app-release.apk](app-release.apk) |
| **Beta** | **0.9.16-beta** | **35** | [latest-beta.json](latest-beta.json) | [app-beta.apk](app-beta.apk) |

- **Stable** : version recommandée pour l'utilisation quotidienne.
- **Beta** : version de test permettant d'évaluer les évolutions avant leur éventuelle intégration dans Stable.

## Télécharger et installer

- [Télécharger Family Hub Stable](app-release.apk)
- [Télécharger Family Hub Beta](app-beta.apk)

Depuis l'application :
1. Ouvrir **Réglages**.
2. Sélectionner le canal souhaité (Stable ou Beta).
3. Utiliser **Vérifier les mises à jour**.
4. Consulter la version proposée et lancer le téléchargement.
5. Confirmer l'installation dans l'installateur Android.

**Compatibilité :** Android 8.0 ou supérieur (API 26).

Android demande une confirmation pour installer les mises à jour. La signature doit rester compatible avec celle de l'application déjà installée.

## Manifestes de mise à jour

L'application utilise deux fichiers JSON :

- [latest.json](latest.json) — canal Stable.
- [latest-beta.json](latest-beta.json) — canal Beta.

Chaque manifeste contient :
- `versionCode` : numéro de build Android.
- `versionName` : version affichée.
- `apkUrl` : URL de téléchargement.
- `sha256` : empreinte du fichier APK.
- `releaseNotes` : notes de version.

Exemple de structure :

```json
{
  "versionCode": 36,
  "versionName": "0.9.7",
  "apkUrl": "https://raw.githubusercontent.com/vincent-deprato/Android-board-releases/main/app-release.apk",
  "sha256": "<empreinte SHA-256 de l'APK>",
  "releaseNotes": "Notes de version"
}
```

L'empreinte SHA-256 permet à l'application de vérifier le fichier téléchargé avant son installation. Après chaque remplacement d'APK, le manifeste correspondant doit être actualisé.

## Versions actuellement publiées

### Stable — 0.9.7 (build 36)

- APK : `app-release.apk`
- Manifeste : `latest.json`
- SHA-256 :

`b512d6bd343982fbdd267173e14a5aa97ba89a5c5ef97a69e01e62afb5afef25`

### Beta — 0.9.16-beta (build 35)

- APK : `app-beta.apk`
- Manifeste : `latest-beta.json`
- SHA-256 :

`2e40e21df09ec0558fd58713820a6b1a7ba288fc8c26f4a64014b23ae07b8807`

## Signature et intégrité

Les APK Family Hub sont signés avec le certificat officiel de l'application. La signature doit rester compatible entre les versions pour permettre les mises à jour sans désinstallation préalable.

Certificat de publication :

- Sujet : `CN=Family Hub, OU=Android, O=Family Hub, L=Toulouse, ST=Occitanie, C=FR`
- Algorithme : RSA 3072 bits
- Empreinte SHA-256 du certificat :

`ed751ec549ce113e626a167d5ea63c237f016302e3f94bf3a6129359a608270d`

Les APK publiés sont vérifiés avec les schémas de signature Android v2 et v3.

À noter : l'empreinte SHA-256 de l'APK est différente de celle du certificat de signature.

## Processus de publication

Les fichiers de ce dépôt sont les artefacts de distribution : APK et manifestes de mise à jour. Le code source et les instructions de compilation sont conservés dans le [dépôt Android-board](https://github.com/vincent-deprato/Android-board).

Principes de publication :

1. Développer et tester les évolutions dans le dépôt source.
2. Intégrer les changements dans `main`.
3. Compiler l'APK depuis `main`.
4. Signer l'APK avec le certificat officiel.
5. Vérifier la version embarquée, la signature et l'empreinte SHA-256.
6. Mettre à jour l'APK et le manifeste du canal concerné.
7. Vérifier le manifeste et le téléchargement après publication.

Les clés privées, mots de passe de signature, secrets API et fichiers de configuration Firebase ne doivent jamais être stockés dans ce dépôt.

## Liens utiles

- [Dépôt source Android-board](https://github.com/vincent-deprato/Android-board)
- [Documentation du projet](https://github.com/vincent-deprato/Android-board#readme)
- [Dépôt des releases](https://github.com/vincent-deprato/Android-board-releases)
- [Pull requests du projet](https://github.com/vincent-deprato/Android-board/pulls)
