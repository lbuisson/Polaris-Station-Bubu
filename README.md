# Polaris-Station-Abyssale-Bubu

<!-- Github-Stats-Bubu · Conserver ce bloc lors des mises à jour. Avant toute suppression de publication, suivre https://github.com/lbuisson/Github-Stats-Bubu/blob/main/MAINTENANCE.md -->
[![Téléchargements ZIP cumulés](https://raw.githubusercontent.com/lbuisson/Github-Stats-Bubu/main/badges/station-total.svg)](https://github.com/lbuisson/Github-Stats-Bubu#classement-des-modules) [![Téléchargements ZIP de la version actuelle](https://raw.githubusercontent.com/lbuisson/Github-Stats-Bubu/main/badges/station-version.svg)](https://github.com/lbuisson/Github-Stats-Bubu#classement-des-modules) [![Nouveaux téléchargements ZIP sur 30 jours](https://raw.githubusercontent.com/lbuisson/Github-Stats-Bubu/main/badges/station-30j.svg)](https://github.com/lbuisson/Github-Stats-Bubu#classement-des-modules)

[Statistiques et historique des téléchargements](https://github.com/lbuisson/Github-Stats-Bubu#readme) · Relevé quotidien des ZIP, mises à jour comprises.
<!-- /Github-Stats-Bubu -->

[Visiter la station en ligne](https://polaris-station.sleek-chime-8666.chatgpt.site/) · [Fiche des six ponts en 4K](https://polaris-station.sleek-chime-8666.chatgpt.site/images/concept.png?v=station121-doc1)

[💗 Soutenir mon travail sur GitHub Sponsors](https://github.com/sponsors/lbuisson?utm_source=chatgpt.com)

[![La station et la plaine abyssale vues depuis le nord-est](station.jpg)](https://polaris-station.sleek-chime-8666.chatgpt.site/)

Six ponts jouables dans **Foundry VTT 14** avec le système **Polaris 3.1** (`polaris31`). Explorez les 341 espaces depuis le garage des Titan jusqu’à la passerelle de commandement. La visite en ligne est accessible à toute personne disposant du lien, sans compte GitHub ni installation de Foundry.

**Version 1.2.3** · Le MJ peut vérifier ses ponts avant import et reprendre les manœuvres au virage. [Lire les notes de version](https://github.com/lbuisson/Polaris-Station-Bubu/releases/tag/v1.2.3).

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

**Depuis des scènes 1.2.x**, mettez à jour le module par son manifeste habituel et rechargez le monde. Aucun nouvel import nécessaire.

**Depuis les scènes 1.0.0 ou 1.1.0**, ramenez les véhicules à leur poste et sauvegardez le monde. Essayez la mise à jour sur une copie isolée. En MJ, ouvrez **Configurer les options → Polaris-Station-Abyssale-Bubu → Importer la station → Vérifier sans modifier**. Vérifiez le bilan. Si les ponts sont reconnus, lancez **Importer les six ponts**. Contrôlez les aménagements des N1, N2, N4 et N5 et le remplacement de la corvette standard par la Sirène. En cas de conflit, conservez vos personnalisations et demandez une reprise assistée. En cas d’interruption pendant l’écriture, restaurez la copie de sauvegarde. Ces consignes remplacent les étapes des anciens journaux.

**Installation manuelle antérieure au manifeste.** Conservez les fichiers sous `assets/POLARIS/polaris-station` et désactivez l’ancien module de vue séparé. Faites vérifier les chemins sur une copie avant la conversion.

**Manœuvre interrompue.** Au virage, relancez **Convoyer un véhicule** et choisissez la sortie ou le retour au poste. Hors du tracé, replacez d’abord le véhicule sur un point indiqué. Une porte manquante ou en double doit être vérifiée par le MJ.

### Galeries et postes d’arrimage

Les tunnels restent droits jusqu’à leur tête mobile. Le coude terminal permet de rejoindre un sas à bâbord, à tribord ou sur le dessus. Chaque poste a une orientation définie.

Les galeries nord du Néolith et de la Sirène ont une portée nominale de 117 m. Au N4, la porte intérieure est décalée de 6 m vers le large. Depuis cette porte, il reste 111 m jusqu’à la tête mobile. Le plancher du commandement se situe à 78 m au-dessus du N1.

| Niveau | Portée droite | Raccord terminal |
| --- | ---: | --- |
| N2 · fret | 117 m | Néolith à bâbord |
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

## Journal des modifications

### 1.2.3 — 29 décembre 2026

**Corrections**

- Un trajet refuse de démarrer si une porte attendue manque ou existe en double. Le message indique son identifiant.
- Après un arrêt au virage, relancez Convoyer un véhicule. Le MJ peut repartir vers la sortie ou revenir au poste. Les portes et les obstacles sont vérifiés à nouveau.

**Migration et mise à jour**

- Depuis une station déjà importée en 1.2.x, rechargez le monde après la mise à jour. Aucun nouvel import nécessaire.
- Depuis la 1.0.0 ou la 1.1.0, sauvegardez votre monde et essayez la reprise sur une copie. Ramenez les véhicules au poste. Dans Importer la station, utilisez Vérifier sans modifier avant d’importer. Les scènes reconnues peuvent être reprises directement. La frégate Sirène remplace la corvette standard du N4. Son ancienne fiche est conservée.
- Si un conflit est signalé, vérifiez le pont indiqué. Ne supprimez pas de personnalisation pour forcer la reprise. En cas d’interruption pendant les écritures, restaurez la sauvegarde.

**Compatibilité**

- Foundry VTT 14.371 et Polaris 3.1. Les compendiums de véhicules restent facultatifs. La reprise au virage concerne deux Titan et les quatre Remora.

### 1.2.2 — 28 décembre 2026

**Corrections**

- Au N4, la frégate Sirène présente sa proue vers le large et son flanc tribord au tunnel. Le pion correspond désormais au plan et à la vignette du pont. Il quitte le quai en marche avant et revient en marche arrière.
- La fermeture du journal de la station permet au journal suivant de s’ouvrir et au MJ de relire les nouveautés dans la même session.

**Migration et mise à jour**

- Depuis la 1.2.0 ou la 1.2.1, terminez les manœuvres, mettez le module à jour et rechargez le monde. Aucune migration ni réimportation des scènes. Si le navigateur affiche encore l’ancien pion, forcez le rechargement de la page.
- Depuis la 1.1.0, sauvegardez le monde, ramenez les véhicules au poste et relancez Importer les six ponts après la mise à jour. Depuis la 1.0.0, passez d’abord par la 1.1.0.

**Compatibilité**

- Foundry VTT 14.371 et Polaris 3.1 (polaris31, version 0.82.0). Les compendiums restent facultatifs. Le correctif concerne le pion fourni avec la station. Les illustrations personnalisées restent inchangées.

### 1.2.1 — 27 décembre 2026

**Corrections**

- Les vignettes Foundry des N1, N2 et N4 reprennent les plans de jeu. Le garage débouche sur la plateforme et les galeries de la Sirène et du Néolith sont alignées au nord.

**Migration et mise à jour**

- Depuis la 1.2.0, mettez le module à jour puis rechargez le monde. Aucune réimportation des scènes ni migration des données n’est nécessaire.
- Depuis la 1.1.0, sauvegardez le monde, ramenez les véhicules au poste et relancez Importer les six ponts après la mise à jour. Depuis la 1.0.0, passez d’abord par la 1.1.0.

**Compatibilité**

- Foundry VTT 14.371 et Polaris 3.1 (polaris31). Les compendiums de véhicules restent facultatifs.

### 1.2.0 — 27 décembre 2026

**Nouveautés**

- Explorez les trois vues 4K de la station depuis le nord-est, le sud et les quais. Les six plans et la visite présentent les mêmes postes d’arrimage.
- À la première ouverture après la mise à jour, chaque MJ peut lire les nouveautés. Pour les retrouver hors ligne, ouvrez Configurer les options → Polaris-Station-Abyssale-Bubu → Journal des modifications.

**Améliorations**

- Au N1, le garage débouche directement sur l’aire circulaire. Deux Titan sont au garage, deux sur la plateforme et deux près des mines.
- Le Néolith au N2 et la Sirène au N4 disposent chacun d’une galerie droite de 117 m au nord. Les deux manchons rejoignent des flancs opposés. Le sas des armures du N4 est au sud.

**Migration et mise à jour**

- Sauvegardez le monde et ramenez les véhicules à leur poste avant la mise à jour. Depuis la 1.1.0, mettez le module à jour puis lancez Importer les six ponts en MJ. Vérifiez vos aménagements aux N1, N2 et N4. Les murs et tuiles de la station y sont adaptés.
- Depuis la 1.0.0, importez d’abord les ponts avec la 1.1.0. L’ouverture du journal ne modifie aucune scène.

**Compatibilité**

- Foundry VTT 14.371 et système Polaris 3.1 (polaris31). Les compendiums de véhicules sont facultatifs. Les personnalisations des zones déplacées restent à vérifier dans chaque monde.

### 1.1.0 — 26 décembre 2026

- Les galeries d’arrimage deviennent rectilignes. La frégate Sirène accueille les délégations au N4.

### 1.0.0 — 20 décembre 2026 (date Git)

- Première installation par manifeste avec les six ponts, le cadrage intégré et les macros de déplacement.

## Crédits

### Univers de Polaris

**Polaris**, un jeu de rôle de Philippe TESSIER.\
© 2016 Black Book Editions - Tous droits réservés.

### Station et module Foundry VTT

Création communautaire indépendante de Laurent Buisson (bubu). Visuels, développement et documentation réalisés avec l’aide de l’IA. Projet sans affiliation officielle avec les éditeurs de Polaris et de Foundry VTT.

[💗 Soutenir mon travail sur GitHub Sponsors](https://github.com/sponsors/lbuisson?utm_source=chatgpt.com)
