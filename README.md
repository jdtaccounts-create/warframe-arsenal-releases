# Arsenal — Releases

Dépôt public des installateurs Windows signés et des manifestes de mise à jour d’Arsenal.

## Rôle du dépôt

Ce dépôt distribue les versions installables de l’application. Il ne contient pas son code source.

## Artefacts publiés

Chaque release peut contenir l’installateur Windows `.exe`, sa signature `.sig` et le manifeste Tauri `latest.json`. Les fichiers sont joints aux [releases](https://github.com/jdtaccounts-create/warframe-arsenal-releases/releases), pas au dossier de code source.

## Mises à jour

Arsenal récupère le manifeste et les installateurs depuis ce dépôt public. L’application n’a pas besoin d’une connexion GitHub pour vérifier ou télécharger une mise à jour.

## Dépôt source

Le code privé est conservé dans [jdtaccounts-create/warframe-arsenal](https://github.com/jdtaccounts-create/warframe-arsenal). GitHub Actions y construit les installateurs signés et les publie ici.

## Données

Les inventaires AlecaFrame et les caches personnels restent sur l’ordinateur et ne sont pas inclus dans les releases.