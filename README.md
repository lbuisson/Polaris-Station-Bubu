# Polaris-Station-Abyssale-Bubu

<!-- Github-Stats-Bubu · Conserver ce bloc lors des mises à jour. Avant toute suppression de publication, suivre https://github.com/lbuisson/Github-Stats-Bubu/blob/main/MAINTENANCE.md -->
[![Téléchargements ZIP cumulés](https://raw.githubusercontent.com/lbuisson/Github-Stats-Bubu/main/badges/station-total.svg)](https://github.com/lbuisson/Github-Stats-Bubu#classement-des-modules) [![Téléchargements ZIP de la version actuelle](https://raw.githubusercontent.com/lbuisson/Github-Stats-Bubu/main/badges/station-version.svg)](https://github.com/lbuisson/Github-Stats-Bubu#classement-des-modules) [![Nouveaux téléchargements ZIP sur 30 jours](https://raw.githubusercontent.com/lbuisson/Github-Stats-Bubu/main/badges/station-30j.svg)](https://github.com/lbuisson/Github-Stats-Bubu#classement-des-modules)

[Statistiques et historique des téléchargements](https://github.com/lbuisson/Github-Stats-Bubu#readme) · Relevé quotidien des ZIP, mises à jour comprises.
<!-- /Github-Stats-Bubu -->

[Visiter la station en ligne](https://polaris-station.sleek-chime-8666.chatgpt.site/) · [Fiche des six ponts en 4K](https://polaris-station.sleek-chime-8666.chatgpt.site/images/concept.png?v=station121-doc1)

[💗 Soutenir mon travail sur GitHub Sponsors](https://github.com/sponsors/lbuisson?utm_source=chatgpt.com)

**Version 1.3.2** · Retrouvez les scènes, les véhicules et les macros dans **Polaris-Station-Bubu**. [Lire les notes de version](https://github.com/lbuisson/Polaris-Station-Bubu/releases/tag/v1.3.2).

[Présentation](#présentation-rapide) · [Installation](#installation-et-mise-à-jour) · [Manuel](#manuel-utilisateur) · [Journal](#journal-des-modifications) · [Crédits](#crédits)

## Présentation rapide

[![La station et la plaine abyssale vues depuis le nord-est](station.jpg)](https://polaris-station.sleek-chime-8666.chatgpt.site/)

Six ponts jouables dans **Foundry VTT 14** avec le système **Polaris 3.1** (`polaris31`). Explorez les 341 espaces depuis le garage des Titan jusqu’à la passerelle de commandement. La visite en ligne est accessible à toute personne disposant du lien, sans compte GitHub ni installation de Foundry.

- **Administrateur** — [Installer le module](#installer-le-module) sur le serveur.
- **MJ** — [Classez les dossiers en 1.3.2](#classer-une-station-déjà-installée), puis [vérifiez les accès](#vérifier-les-accès) sans réimporter les ponts.
- **Joueur** — [Repérez votre pont](#en-jeu), puis demandez le transfert au MJ depuis la cabine ou l’escalier.

## Installation et mise à jour

### Installer le module

Le MJ ou l’administrateur du serveur installe le module une seule fois. Les joueurs rejoignent ensuite la partie normalement.

1. Dans la configuration de Foundry, ouvrez **Modules complémentaires → Installer un module**.
2. Collez cette adresse dans le champ **URL du manifeste** et cliquez sur **Installer**.

```text
https://github.com/lbuisson/Polaris-Station-Bubu/releases/latest/download/module.json
```

3. Attendez la fin du téléchargement (environ 1 Go). Dans un monde **Polaris 3.1**, ouvrez **Gérer les modules**, activez **Polaris-Station-Abyssale-Bubu** et enregistrez. Si vous avez les compendiums Polaris, activez-les avant l’import pour utiliser leurs fiches de véhicules. Les six modèles disposent aussi de fiches de secours.
4. En MJ, ouvrez **Configurer les options → Polaris-Station-Abyssale-Bubu → Importer la station**, puis **Importer les six ponts**.
5. Retrouvez **Polaris-Station-Bubu** dans Scènes, Acteurs et Macros. Glissez les macros **Polaris · Convoyer un véhicule** et **Polaris · Changer de pont** sur votre barre de raccourcis.

Le module intègre le cadrage et l’arrimage. Laissez-le installé et actif pour conserver les ressources des scènes et les macros. Le [ZIP stable 1.3.2](https://github.com/lbuisson/Polaris-Station-Bubu/releases/download/v1.3.2/Polaris-Station-Abyssale-Bubu-1.3.2.zip) et le manifeste figurent aussi dans la [dernière publication](https://github.com/lbuisson/Polaris-Station-Bubu/releases/latest). Les archives automatiques « Source code » de GitHub contiennent uniquement les fichiers du dépôt de diffusion.

### Mettre à jour une station existante

Sauvegardez le monde et vos scènes personnalisées avant la mise à jour.

**Depuis les versions 1.3.x ou 1.2.x**, terminez les manœuvres, mettez à jour le module par son manifeste habituel et rechargez le monde. Aucun nouvel import nécessaire.

#### Classer une station déjà installée

1. **MJ** — Ouvrez **Configurer les options → Polaris-Station-Abyssale-Bubu → Importer la station**. Une seule personne effectue le classement.
2. Choisissez **Classer les dossiers existants**. Le module renomme son dossier de scènes d’origine et range les documents de la Station restés à la racine. Il conserve les identifiants, les pions et vos classements personnalisés.
3. Après **Classement terminé.**, vérifiez le dossier **Polaris-Station-Bubu** dans chacun des répertoires **Scènes**, **Acteurs** et **Macros**. Si vous relancez la commande sans changement, **Aucun document à reclasser.** confirme que le rangement est à jour.

![Classement terminé dans la fenêtre d’import. Le bouton de classement se trouve au-dessus du diagnostic et de l’import des ponts.](docs/classement-1.3.2.png)

*Station 1.3.2 · Capture du MJ sous Foundry 14.371. Pour ranger une station existante, utilisez le premier bouton. Le bouton du bas importe les six ponts.*

**Un dossier personnel porte déjà ce nom à la racine ?** Le module interrompt le classement avant toute modification. Vérifiez le contenu du dossier en conflit, donnez-lui un autre nom si nécessaire, puis relancez le classement.

#### Reprendre une ancienne installation

**Depuis les scènes 1.0.0 ou 1.1.0**, ramenez les véhicules à leur poste et sauvegardez le monde. Essayez la mise à jour sur une copie isolée. En MJ, ouvrez **Configurer les options → Polaris-Station-Abyssale-Bubu → Importer la station → Vérifier sans modifier**. Vérifiez le bilan. Si les ponts sont reconnus, lancez **Importer les six ponts**. Contrôlez les aménagements des N1, N2, N4 et N5 et le remplacement de la corvette standard par la Sirène. En cas de conflit, conservez vos personnalisations et demandez une reprise assistée. En cas d’interruption pendant l’écriture, restaurez la copie de sauvegarde. Ces consignes remplacent les étapes des anciens journaux.

**Installation manuelle antérieure au manifeste.** Conservez les fichiers sous `assets/POLARIS/polaris-station` et désactivez l’ancien module de vue séparé. Faites vérifier les chemins sur une copie avant la conversion.

**Manœuvre interrompue.** Au virage, relancez **Convoyer un véhicule** et choisissez la sortie ou le retour au poste. Hors du tracé, replacez d’abord le véhicule sur un point indiqué. Une porte manquante ou en double doit être vérifiée par le MJ.

## Manuel utilisateur

### En jeu

Les six plans utilisent le même repère à **64 pixels par mètre**. Le cadrage suit les changements de pont. La [carte interactive](https://polaris-station.sleek-chime-8666.chatgpt.site/#niveaux) permet de préparer une séance.

| Pont | Lieux et accès |
| --- | --- |
| N6 | Commandement, sécurité, entraînement et infirmerie |
| N5 | Quartiers des officiers, sas des armures et hangar des quatre Remora |
| N4 | Ambassades, salle de bal, arène aquatique et frégate Sirène |
| N3 | Habitations, boutiques, bains et clinique |
| N2 | Port, capitainerie, cale sèche, Néolith, Vestal et Swordfish |
| N1 | Machines, ateliers, conduites et rampe des six Titan |

### Repères de la station · MJ

Dans les **outils des pions**, cliquez sur le repère de localisation. Essayez « clinique », « Titan 3 », « quai nord » ou « N2:CAP ». Le panneau couvre les 341 locaux, les 14 repères extérieurs et les 14 véhicules. La recherche ignore les accents. Les flèches changent la sélection, Entrée affiche le résultat et Échap ferme le panneau.

- **Voir** consulte le pont localement. Un cercle temporaire indique la cible. Un véhicule est localisé par son pion actuel, même après déplacement. Une scène ou un mobile en double demande une vérification.
- **Revenir** retrouve le pont, le centre et le zoom précédents. Les douze dernières vues restent dans la session du MJ.
- **Vérifier l’accès** lit les portes ou les obstacles au moment du clic. Recommencez si la situation change. La macro de convoyage refait ses contrôles. Un accès libre ne garantit ni la pression du sas ni la possibilité d’embarquer.

### Convoyer un véhicule

Sélectionnez un véhicule à son poste. Dégagez le trajet. Fermez la porte du manchon pour le Néolith, le Vestal ou la Sirène, ou ouvrez les portes traversées pour les autres véhicules. Lancez la macro et attendez l’arrêt avant le retour. Pour l’arrimage manuel, relâchez le pion à 75 cm ou moins de son poste libre avec les sas dans la bonne position.

![La Sirène au N4, reliée à la galerie par le sas tribord au milieu de la coque](docs/sirene-1.2.4.jpg)

*Foundry 14.371 · Station 1.2.4. Au N4, repérez le raccord de la galerie à tribord. Fermez la porte du manchon avant de lancer le convoyage.*

### Changer de pont

Le MJ actif sélectionne un personnage dans une cabine A ou B ou sur un escalier S1 ou S2. Ouvrez les portes aux deux extrémités pour les ascenseurs. Seul le N6 comporte des portes d’escalier. Lancez **Changer de pont** et choisissez un niveau voisin. Si deux scènes contiennent le même identifiant de pion après une interruption, vérifiez les deux fiches avant toute reprise. Le module bloque un nouveau passage de ce pion.

**Exemple du N2 au N3.** Le joueur amène le personnage dans la cabine A et indique le pont souhaité. Le MJ actif vérifie les deux portes, sélectionne le pion et choisit le N3. À l’arrivée, vérifiez que le pion est présent une seule fois. Si une porte manque ou si deux scènes correspondent au même palier, contrôlez les accès avant de recommencer.

### Vérifier les accès

Dans **Importer la station**, cliquez sur **Vérifier sans modifier**. Pour un plan actuel, distinguez les accès à vérifier des écarts locaux. Une orientation ou une position différente peut simplement indiquer une manœuvre en cours. Les contrôles portent sur les portes référencées et les véhicules de la station. Les autres aménagements restent à vérifier par le MJ.

**Néolith.** La coque est donnée pour 45 m de long et 4 m de diamètre. Le pion occupe 45 × 9,16 m sur le plan, dessin compris. Le convoyage vérifie le passage réservé et l’emprise orientée des obstacles. L’arrimage vérifie la place libre avec les dimensions des pions. Le diamètre de coque ne remplace pas cette emprise.

<details>
<summary>Journal du MJ en 1.3.2</summary>

Pour relire les notes hors ligne, ouvrez **Paramètres de la partie → Polaris-Station-Abyssale-Bubu → Journal des modifications** avec un compte MJ. Les joueurs ne reçoivent pas cette fenêtre.

![Journal de la Station avec le bandeau Ω et les versions dépliables](docs/journal-1.3.2.png)

*Aperçu du journal du MJ. Sélectionnez une version pour afficher ses notes. Après une mise à jour de plusieurs modules, fermez chaque journal pour lire le suivant.*

</details>

### Galeries et postes d’arrimage

Les tunnels restent droits jusqu’à leur tête mobile. Le coude terminal permet de rejoindre un sas à bâbord, à tribord ou sur le dessus. Chaque poste a une orientation définie.

Les galeries nord du Néolith et de la Sirène ont une portée nominale de 117 m. Au N4, la porte intérieure est décalée de 6 m vers le large. Depuis cette porte, il reste 111 m jusqu’à la tête mobile. Le plancher du commandement se situe à 78 m au-dessus du N1.

| Niveau | Portée droite | Raccord terminal |
| --- | ---: | --- |
| N2 · fret | 117 m | Néolith à bâbord |
| N2 · voyageurs | 95 m | Vestal par le dessus |
| N4 · ambassades | 117 m | Frégate Sirène à tribord, au milieu de sa coque de 125 m |
| N5 · chasseurs | 49 m | Deux bras dorsaux dans le hangar des Remora |

[Signaler un problème](https://github.com/lbuisson/Polaris-Station-Bubu/issues) en précisant le pont, l’action et les versions de Foundry et de Polaris.

## Journal des modifications

### 1.3.2 — 1 janvier 2027

**Corrections**

- Le dossier **Polaris-Station-Bubu** regroupe désormais les six ponts dans Scènes, les six fiches de véhicules dans Acteurs et les deux commandes dans Macros. Les quatorze pions conservent leurs liens avec les fiches.

**Performances**

- Le téléchargement est allégé par compression sans perte du fond marin et des fichiers du module. Les plans et les trois vues 4K conservent leur définition.

**Migration et mise à jour**

- MJ, sauvegardez le monde avant la mise à jour. Pour une station déjà installée, ouvrez **Configurer les options → Importer la station → Classer les dossiers existants**. Le classement se fait sur demande, sans réimporter les scènes.
- Les documents rangés dans vos propres dossiers y restent. En cas de conflit, vérifiez les noms signalés avant de relancer le classement.

**Compatibilité**

- Foundry VTT 14 et Polaris 3.1. Les compendiums restent facultatifs.

### 1.3.1 — 1 janvier 2027

**Corrections**

- Le journal de la Station reprend le bandeau Ω et les couleurs des autres modules Polaris. Chaque version se déplie séparément et sa date reste visible lorsqu’elle est repliée.
- Le MJ peut faire défiler les notes au clavier et retrouver le journal dans les options du module.

**Migration et mise à jour**

- Depuis la 1.3.0, rechargez le monde après la mise à jour. Aucun réimport des scènes ni réglage supplémentaire.

### 1.3.0 — 1 janvier 2027

**Nouveautés**

- MJ, ouvrez « Repères de la station » dans les outils des pions. Recherchez un lieu, un accès ou un véhicule. « Voir » centre votre écran sur le résultat et « Revenir » restaure le pont et le zoom précédents.
- « Vérifier l’accès » indique les portes du lieu ou les obstacles du trajet. Utilisez ensuite les macros habituelles pour agir. Le diagnostic ne déplace aucun pion.

**Migration et mise à jour**

- Depuis la 1.2.x, terminez les manœuvres, sauvegardez le monde et rechargez-le après la mise à jour. Aucun réimport des scènes. Testez les anciens ponts sur une copie avant reprise.

**Compatibilité**

- Foundry VTT 14 et Polaris 3.1. Compendiums et modules complémentaires facultatifs.

### 1.2.4 — 30 décembre 2026

**Corrections**

- Changer de pont contrôle les deux paliers et signale les scènes ambiguës ou les portes manquantes, déplacées ou dupliquées. Si plusieurs MJ sont connectés, seul le MJ actif désigné par Foundry peut transférer un personnage.
- Le passage conserve l’identifiant du pion. Si Foundry annule le retrait au départ, la copie intacte créée à l’arrivée est retirée. Si le résultat est incertain, vérifiez les deux scènes et les identifiants indiqués avant de reprendre.
- Vérifier sans modifier distingue la révision du plan, les accès et les écarts locaux des véhicules. Un véhicule absent peut correspondre à un choix du MJ. Le contrôle ne le recrée pas.
- Le journal de la Station peut s’ouvrir après une attente si la file commune reste bloquée et qu’aucun autre journal n’est visible. Cette reprise concerne la fenêtre de la Station uniquement.
- Les descriptions de secours du Néolith et du Vestal reprennent celles des Compendiums 0.88.0. Les fiches existantes et les dimensions des pions sont conservées.

**Migration et mise à jour**

- Depuis la 1.2.x, terminez les transferts, mettez le module à jour et rechargez le monde. Aucun nouvel import nécessaire. Pour les ponts antérieurs, sauvegardez le monde et vérifiez la reprise sur une copie.

**Compatibilité**

- Foundry VTT 14.371 et Polaris 3.1. Les autres modules restent facultatifs.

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
