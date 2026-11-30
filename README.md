# Gestion de stock · mises à jour

Ce dépôt sert uniquement à distribuer les mises à jour du logiciel **Gestion de stock**.

Chaque version est publiée dans [Releases](https://github.com/badrlaamarti6-del/gestion-stock-mises-a-jour/releases) avec deux fichiers :

- `version.json` : le numéro de la dernière version, ce qui change, et la signature
- `gestion-stock-<version>.zip` : les fichiers du programme

Au démarrage, le logiciel lit `version.json`. Si une version plus récente existe, il propose de l'installer. Il vérifie la signature de l'éditeur avant d'installer quoi que ce soit, et refuse tout fichier modifié.

Le logiciel n'envoie aucune information : pas de compte, pas de statistiques, rien sur le magasin ni sur ses clients. Les données restent sur le PC du commerçant.
