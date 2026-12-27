# Polaris-Station-Abyssale-Bubu

<!-- Polaris-Stats-Bubu · Conserver ce bloc lors des mises à jour. Avant toute suppression de publication, suivre https://github.com/lbuisson/Polaris-Stats-Bubu/blob/main/MAINTENANCE.md -->
[![Téléchargements ZIP cumulés](https://raw.githubusercontent.com/lbuisson/Polaris-Stats-Bubu/main/badges/station-total.svg)](https://github.com/lbuisson/Polaris-Stats-Bubu#classement-des-modules) [![Téléchargements ZIP de la version actuelle](https://raw.githubusercontent.com/lbuisson/Polaris-Stats-Bubu/main/badges/station-version.svg)](https://github.com/lbuisson/Polaris-Stats-Bubu#classement-des-modules) [![Nouveaux téléchargements ZIP sur 30 jours](https://raw.githubusercontent.com/lbuisson/Polaris-Stats-Bubu/main/badges/station-30j.svg)](https://github.com/lbuisson/Polaris-Stats-Bubu#classement-des-modules)

[Statistiques et historique des téléchargements](https://github.com/lbuisson/Polaris-Stats-Bubu#readme) · Relevé quotidien des ZIP, mises à jour comprises.
<!-- /Polaris-Stats-Bubu -->

[Visiter la station en ligne](https://polaris-station.sleek-chime-8666.chatgpt.site/) 

[💗 Soutenir mon travail sur GitHub Sponsors](https://github.com/sponsors/lbuisson?utm_source=chatgpt.com)

[![La station et la plaine abyssale vues depuis le nord-est](station.jpg)](https://polaris-station.sleek-chime-8666.chatgpt.site/)

Six ponts jouables dans **Foundry VTT 14** avec le système **Polaris 3.1** (`polaris31`). Explorez les 341 espaces depuis le garage des Titan jusqu’à la passerelle de commandement. La visite en ligne est accessible à toute personne disposant du lien, sans compte GitHub ni installation de Foundry.

## Installer le module

Le MJ ou l’administrateur du serveur installe le module une seule fois. Les joueurs rejoignent ensuite la partie normalement.

1. Dans la configuration de Foundry, ouvrez **Modules complémentaires → Installer un module**.
2. Collez cette adresse dans le champ **URL du manifeste** et cliquez sur **Installer**.

```text
https://github.com/lbuisson/Polaris-Station-Bubu/releases/latest/download/module.json
```

3. Attendez la fin du téléchargement (environ 1 Go). Dans un monde **Polaris 3.1**, ouvrez **Gérer les modules**, activez **Polaris-Station-Abyssale-Bubu** et enregistrez. Si vous avez les compendiums Polaris, activez-les avant l’import pour utiliser leurs fiches de véhicules. Les six modèles disposent aussi de fiches de secours.
4. En MJ, ouvrez **Configurer les options → Polaris-Station-Abyssale-Bubu → Importer la station**, puis **Importer les six ponts**.
5. Ouvrez le dossier **polaris-station** dans les scènes. Glissez les macros **Polaris · Convoyer un véhicule** et **Polaris · Changer de pont** sur votre barre de raccourcis.

Le module intègre le cadrage et l’arrimage. Laissez-le installé et actif pour conserver les ressources des scènes et les macros. Le ZIP et le manifeste figurent aussi dans la [dernière publication](https://github.com/lbuisson/Polaris-Station-Bubu/releases/latest). Les archives automatiques « Source code » de GitHub contiennent uniquement les fichiers du dépôt de diffusion.

### Mettre à jour une station existante

Sauvegardez le monde et ramenez les navires à quai avant de fermer la partie. Dans **Modules complémentaires**, mettez à jour le module existant. Son nom affiché change, son identifiant `polaris-station` et son manifeste restent les mêmes. En MJ, relancez **Importer les six ponts** une fois pour actualiser les scènes. Vérifiez vos aménagements aux points d’arrimage des N2, N4 et N5. Les éléments gérés par la station à ces emplacements sont remplacés.

Pour une installation manuelle antérieure au manifeste, gardez les ressources sous `assets/POLARIS/polaris-station` et désactivez l’ancien module de vue séparé. Le test de migration concerne la version 1.0.0 installée par manifeste.

### Galeries de la version 1.1.0

Les tunnels restent droits jusqu’à leur tête mobile. Le coude terminal permet de rejoindre un sas à bâbord, à tribord ou sur le dessus. Chaque poste a une orientation définie.

| Niveau | Portée droite | Raccord terminal |
| --- | ---: | --- |
| N2 · fret | 77 m | Néolith à bâbord |
| N2 · voyageurs | 95 m | Vestal par le dessus |
| N4 · ambassades | 117 m | Frégate Sirène à tribord, au milieu de sa coque de 125 m |
| N5 · chasseurs | 49 m | Deux bras dorsaux dans le hangar des Remora |

## En jeu

Les six plans utilisent le même repère à **64 pixels par mètre**. Le cadrage suit les changements de pont. La [carte interactive](https://polaris-station.sleek-chime-8666.chatgpt.site/#niveaux) permet de préparer une séance.

| Pont | Lieux et accès |
| --- | --- |
| N6 | Commandement, sécurité, entraînement et infirmerie |
| N5 | Quartiers des officiers, sas des armures et hangar des quatre Remora |
| N4 | Ambassades, salle de bal, arène aquatique et frégate Sirène |
| N3 | Habitations, boutiques, bains et clinique |
| N2 | Port, capitainerie, cale sèche, Néolith, Vestal et Swordfish |
| N1 | Machines, ateliers, conduites et rampe des six Titan |

**Convoyage.** Sélectionnez un véhicule à son poste. Dégagez le trajet. Fermez la porte du manchon pour le Néolith, le Vestal ou la Sirène, ou ouvrez les portes traversées pour les autres véhicules. Lancez la macro et attendez l’arrêt avant le retour. Pour l’arrimage manuel, relâchez le pion à 75 cm ou moins de son poste libre avec les sas dans la bonne position.

**Transfert.** Sélectionnez un personnage dans une cabine A ou B ou sur un palier S1 ou S2. Ouvrez les portes nécessaires aux deux niveaux. Lancez la macro de changement de pont et choisissez le niveau voisin.

[Signaler un problème](https://github.com/lbuisson/Polaris-Station-Bubu/issues) en précisant le pont, l’action et les versions de Foundry et de Polaris.

## Crédits

### Univers de Polaris

**Polaris**, un jeu de rôle de Philippe TESSIER.\
© 2016 Black Book Editions - Tous droits réservés.

### Station et module Foundry VTT

Création communautaire indépendante de Laurent Buisson (bubu). Visuels, développement et documentation réalisés avec l’aide de l’IA. Projet sans affiliation officielle avec les éditeurs de Polaris et de Foundry VTT.

[💗 Soutenir mon travail sur GitHub Sponsors](https://github.com/sponsors/lbuisson?utm_source=chatgpt.com)
