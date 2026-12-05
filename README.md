# Gravit Bookmarks

**Et si vos raccourcis avaient leur propre système solaire ?**

Gravit Bookmarks est un utilitaire gratuit pour Windows qui transforme vos favoris web et vos raccourcis de bureau en petites planètes personnalisables. Le projet est né d'une idée simple : pourquoi se contenter des traditionnelles icônes Windows lorsqu'on pourrait donner un peu de personnalité à son bureau ?

Chaque planète possède sa propre apparence, composée à partir d'un système graphique procédural : couleurs, textures, reliefs, anneaux, bandes gazeuses et petits satellites se combinent pour produire une multitude de variations. Les planètes web ouvrent vos sites favoris, tandis que les raccourcis Windows personnalisés conservent leur fonctionnement habituel dans l'Explorateur.

Le résultat ? Un véritable petit univers graphique, directement intégré à votre environnement de travail. 

![Gravit Bookmarks en situation sur le bureau Windows](./Gravit-Bookmarks-EnSituation.jpg)

[Télécharger la dernière version de Gravit Bookmarks pour Windows x64](https://github.com/srdrouin/gravit-bookmarks/releases/latest/download/Gravit-Bookmarks-Setup-x64.exe) · [Historique des versions](https://github.com/srdrouin/gravit-bookmarks/releases)

## Principales fonctionnalités

- **Favoris web planétaires** : affichez vos sites favoris sous forme de petites planètes directement sur le bureau.
- **Personnalisation des raccourcis Windows** : transformez individuellement les icônes de vos raccourcis `.lnk`, sans modifier leur fonctionnement natif.
- **Génération graphique procédurale** : chaque planète combine différents reliefs, couleurs, anneaux, satellites et ornements.
- **Couleurs issues des icônes originales** : Gravit utilise les favicons des sites et les icônes des programmes pour créer des matières colorées et floutées.
- **Personnalisation manuelle** : choisissez vos couleurs, ajustez le flou et régénérez les compositions à votre convenance.
- **Interactions sur le bureau** : double-clic pour ouvrir un favori web et effets visuels au survol.
- **Administration intégrée** : gérez vos favoris et raccourcis depuis une interface sombre inspirée des consoles astronomiques.
- **Création de raccourcis Windows** directement depuis l'application.
- **Restauration des icônes originales** des raccourcis Windows personnalisés.
- **Import et export de configuration** pour sauvegarder vos favoris et préférences.
- **Intégration discrète à Windows** grâce à la zone de notification.
- **Application gratuite**, sans publicité, abonnement ni compte utilisateur.

### Nouveautés de la version 2.3.0

Gravit Bookmarks offre désormais davantage de liberté dans la gestion des raccourcis Windows :

- **Édition des raccourcis** : modification directe du nom, de la cible, du dossier de travail et des arguments depuis Gravit.
- **Réassociation simplifiée** : possibilité de personnaliser un raccourci remplacé ou modifié sans être bloqué par son ancienne identité.
- **Réinitialisation individuelle** : remise à zéro des informations conservées par Gravit pour un raccourci, sans supprimer le fichier Windows.
- **Gestion améliorée des conflits** : davantage de contrôle pour l'utilisateur, tout en préservant les mécanismes de sauvegarde et de restauration.

## Un univers sur votre bureau

Gravit Bookmarks propose deux manières de personnaliser votre environnement.

### Les planètes web

Les favoris web prennent place sur le bureau sous forme de petits corps célestes interactifs. Chaque planète est générée à partir d'un assemblage procédural, avec la possibilité d'utiliser les couleurs du favicon du site ou une couleur choisie manuellement.

Un double-clic ouvre le site dans votre navigateur par défaut. Un clic droit donne accès à des options d'ouverture complémentaires. Les favoris peuvent être ajoutés, modifiés, supprimés et réorganisés depuis l'administration de Gravit.

### Les raccourcis Windows

Gravit peut également personnaliser les raccourcis Windows déjà présents sur votre bureau. Contrairement aux favoris web, ces planètes sont de véritables icônes Windows au format `.ico`, appliquées directement aux fichiers `.lnk`.

Leur position, leur nom, leur menu contextuel et leur comportement restent gérés par l'Explorateur Windows. La personnalisation est entièrement facultative : chaque raccourci peut être sélectionné individuellement et son icône d'origine peut être restaurée à tout moment.

Les autres icônes du bureau ne sont pas modifiées.

## Une infinité de petits mondes

La singularité de Gravit réside dans sa bibliothèque graphique procédurale. Plutôt que d'utiliser un catalogue d'icônes prédessinées, le logiciel assemble différents composants visuels pour créer ses planètes : sphères colorées, reliefs, bandes atmosphériques, nuages, anneaux et satellites. Les combinaisons permettent d'obtenir des planètes visuellement distinctes, tout en conservant une identité graphique commune.

Une planète dont l'apparence vous convient peut être conservée. Vous pouvez également demander une nouvelle génération lorsque vous souhaitez varier les compositions.

## Installation

Gravit Bookmarks est compatible avec **Windows 10 et Windows 11 (64 bits)**. Téléchargez l'installateur depuis la dernière Release GitHub et lancez-le.

L'installation s'effectue dans le compte Windows de l'utilisateur. Gravit peut ainsi démarrer automatiquement à l'ouverture de la session, avec son icône disponible dans la zone de notification.

L'application utilise Microsoft WebView2 pour son interface d'administration. Ce composant est présent sur la plupart des ordinateurs Windows récents. L'installateur peut le télécharger si nécessaire.

Gravit fonctionne localement. Une connexion Internet est utilisée uniquement pour rechercher les favicons des sites enregistrés.

L'application étant distribuée sans certificat commercial de signature de code, Windows SmartScreen peut afficher un avertissement lors de l'installation.

## Sous le capot

Gravit Bookmarks associe les technologies web **HTML, CSS et JavaScript** à **Tauri 2, Rust et aux API natives Win32**. Cette architecture permet de proposer une interface d'administration moderne tout en intégrant les planètes directement à l'environnement du bureau Windows. 

La génération graphique repose sur un système de composants réutilisables, également employé pour produire les fichiers d'icônes des raccourcis Windows.

## Philosophie

Gravit Bookmarks ne cherche pas à remplacer l'Explorateur Windows ni à devenir un environnement de bureau alternatif. Il propose simplement de rendre une fonctionnalité quotidienne un peu plus agréable, en associant personnalisation, ergonomie et plaisir visuel.

Parce qu'un bureau informatique peut être fonctionnel, organisé… et avoir un peu de poésie !

## À propos de l'auteur

Gravit Bookmarks est une création de **[Sébastien Drouin](https://www.aetherium.fr/)**, designer graphique, concepteur web et formateur.


## Licence et distribution

Gravit Bookmarks est un **logiciel propriétaire distribué gratuitement (freeware)**, sans publicité, abonnement ni limitation de durée.

Son utilisation est autorisée dans un cadre personnel comme professionnel. Son code source n'est pas distribué publiquement.

Les archives « Source code » générées automatiquement par GitHub contiennent uniquement les fichiers publics de présentation et de licence du dépôt, et non les sources de développement de Gravit.

Gravit Bookmarks utilise plusieurs composants open source, notamment Tauri et Rust, dont les licences applicables sont respectées.

2026 Sébastien Drouin — Tous droits réservés sur les éléments originaux du logiciel.

[Licence de Gravit Bookmarks](./LICENSE.md) · [Licences des composants tiers](./THIRD-PARTY-LICENSES.md)
