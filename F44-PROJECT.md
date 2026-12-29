# F44 FullMap — projet indépendant / aperçu 0.2.2

Objectif: retrouver une carte de navigation CarPlay (Waze, Plans ou Google Maps) plus large sur le combiné iDrive 7 sans modifier Mon Vitals ni flasher le combiné. Le premier essai est uniquement à l'arrêt, véhicule en P et frein de stationnement engagé. La compatibilité et le retour aux indications d'origine doivent être vérifiés avant toute autre version.

## Base examinée et retenue

- Robert Nisipeanu, [Maps on cluster](https://github.com/robertnisipeanu/idrive-apps): fenêtre BMW native 1088×480, sous les cadrans; `panel` 1920×720 au-dessus des cadrans.
- Sorin, [Map on whole cluster 0.2.1](https://github.com/sorinacio/idrive-apps/releases/tag/robertn_fullview%400.2.1): application séparée avec masque, carte 1632×540, retour au mode BMW quand les capacités du renderer, le flux, la vitesse ou la police ne sont pas disponibles. Base verrouillée au commit `371543ec6a9b32ec4f6df7d3f3a2235db190f5e8`.
- Cjt, [ID7-FullMap](https://github.com/Cjt131222/ID7-FullMap/releases): développement, explicitement non validé sur véhicule. Paul Kim est revenu au format natif après son essai 1088×720. [DWZ ID7 Safe Map](https://github.com/dwz365365/id7f) a retiré son prototype plein écran car il recouvrait les informations BMW. Le projet Aura est une refonte plus large et ne convient pas à une extension minimale.

Le panneau 1920×720 n'est pas une couche située derrière les cadrans. Le masque conserve des portions natives; Sorin redessine la vitesse et certaines pages du BC à partir de données BMW. Les libellés, cadrans et pop-ups BMW ne sont pas garantis intacts sur la F44. Il n'est pas promis que tous les widgets restent natifs: le combiné masque notamment le widget média quand `panel` est actif. Ne pas utiliser cet aperçu en roulant.

## Aperçu F44

Notre app 0.2.2 garde les mécanismes de Sorin, le masque et les layouts. Nouvelle installation désactivée; l'utilisateur active la carte pour l'essai. Dès une vitesse non nulle annoncée par Vehicle2, la carte repasse en mode normal et l'aperçu se désarme. Une valeur de vitesse invalide masque immédiatement l'aperçu. Le verrou logiciel est expérimental, ne certifie pas l'immobilisation, et ne remplace pas l'essai véhicule immobilisé. Aucune modification du binaire CarPlay, du service `waze-on-cluster`, ni du renderer de Sorin dans ce patch. Le service `fullview` copie la police BMW sur le véhicule (non fournie dans le dépôt) et réserve la priorité aux listes de la voiture selon le fork.

## Versions et dépendances

- `robertn_fullview` 0.2.2, paquet source compilé par le MGU Store (`build: unit`), GPL-3.0-or-later.
- `cluster-render` 0.11.91 de Sorin (avec `host_mask`, `host_layout`, `host_layers`, `text`). Le renderer Robert officiel 0.11.6 n'expose pas toutes ces capacités. `fullview` 0.1.0 de Sorin.
- `waze-on-cluster` 0.21.6 ou compatible et Maps on cluster officiel, `mgu-deploy` 0.8.35 au minimum.
- Combiné KOMBI4 1920×720 requis. Dimensions, version du MGU, compatibilité du HUD F44 et versions réellement installées à confirmer avant installation. L'ancien F44 HUD Bridge 0.13.0 ciblait `cluster-render` 0.8.13 et `waze-on-cluster` 0.14.16. Dépendances différentes: ne pas mettre les deux moteurs en concurrence et ne pas désinstaller l'ancienne extension sans plan de restauration. Garder les sources officielles nécessaires et noter les versions présentes.

## Validation hors véhicule

Six suites de tests de Sorin passent sur Node 22.24.0, y compris les ajouts pour l'aperçu: refus d'une couche non masquée, perte de connexion, vitesse positive, invalidité, et retour au modèle natif. Aucun essai sur le véhicule ni SDK BMW réel. Voir `verification/app-tests.log` et `verification/verified-artifacts.json`. Les binaires Sorin sont vérifiés par la taille et SHA-256 du catalogue publié; leur signature ou sûreté ne sont pas certifiées. Le code de la police n'a pas été exercé avec la police BMW.

## Première installation / retour arrière

1. Vérifier les versions réellement installées dans MGU Store et la résolution du combiné; aucune installation automatique à distance. En cas de conflit avec l'ancien HUD, ne pas procéder avant d'avoir défini la restauration.
2. À l'arrêt, véhicule en P, vérifier d'abord la carte standard dans Apple CarPlay; capturer le combiné de référence. Ajouter la source de notre catalogue uniquement une fois publiée, installer le complément F44 FullMap (dépendances ci-dessus) et vérifier que l'aperçu est initialement désactivé. L'application n'est pas une mise à jour de `robertn_waze_cluster`.
3. Cocher l'aperçu, comparer le rendu à la référence: cadrans, vitesse BMW, témoins, pop-ups (porte ouverte), widget média, navigation BMW et HUD. Décocher et confirmer le retour à l'affichage BMW. Déconnecter CarPlay et redémarrer à l'arrêt, vérifier l'absence d'écran noir et le retour au montage initial. Ne pas déplacer la voiture tant que le mode est actif. Tester aussi le refus d'une version du renderer incompatible en laboratoire, pas en forçant des scènes sur le combiné.
4. Retour: décocher, retirer le complément et son helper `fullview` si installé uniquement pour lui; restaurer le renderer officiel ou la version F44 précédemment fonctionnelle, puis redémarrer à l'arrêt. Éviter la suppression de données ou de patch CarPlay d'une autre application. Contrôler chaque indication BMW après retour.

La version de route ne sera pas déclarée prête sans validation physique du modèle et du comportement des indications et alertes.

## Origine et licences

Fork de [`sorinacio/idrive-apps`](https://github.com/sorinacio/idrive-apps), dérivé de [`robertnisipeanu/idrive-apps`](https://github.com/robertnisipeanu/idrive-apps). GPL-3.0-or-later; conserver toutes les notices, y compris Apache/MIT/MPL des composants tiers. Aucun SDK BMW ni police BMW n'est distribué. Les sources du projet et le correctif sont publiables avec le code source complet quand l'accès GitHub sera prêt.
