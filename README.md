# Chants de Victoire Historique
**Un recueil de cantiques chrétiens conçu pour lire, chanter et transmettre.**

Chants de Victoire Historique met le recueil de cantiques chrétiens à portée de main. Les paroles sont incluses dans l’application : vous pouvez les consulter sans connexion, retrouver un chant par son titre, son numéro, son auteur, son thème ou quelques mots de ses paroles, et découvrir son contexte historique. L’application permet aussi de garder des favoris, de suivre les paroles en plein écran et d’écrire, modifier ou partager ses propres chants.

Le projet reprend la structure familière d’un recueil numéroté et la complète avec des outils pratiques pour la méditation personnelle et le chant en assemblée. L’interface et les paroles de l’application sont en français.

> **Version 1.0.0 :** pour télécharger l’application, rendez-vous sur le [site officiel Chants de Victoire Historique](https://chantsdevictoirehistoirque.cybernet1819.workers.dev/), puis utilisez son bouton de téléchargement.

---

## Table des matières
- [Présentation](#presentation)
- [Données des cantiques](#donnees-des-cantiques)
- [Architecture du projet](#architecture-du-projet)
- [Fonctionnement hors connexion](#fonctionnement-hors-connexion)
- [Installation et exécution](#installation-et-execution)
- [Notes propres aux plateformes](#notes-propres-aux-plateformes)
- [Structure du projet](#structure-du-projet)
- [Limites connues et éléments à compléter](#limites-connues-et-elements-a-completer)
- [Sources et droits relatifs au contenu](#sources-et-droits-relatifs-au-contenu)

---

## Présentation

### Parcourir le recueil
L’onglet **Chants** présente le recueil fourni avec l’application : **457 entrées** au total, soit **414 cantiques numérotés** (numéros de `1` à `400`, avec 28 variantes alphabétiques telles que `25a`, `25b`, `31a` et `31b`) et **43 chorals courts**, intitulés `Choral 1` à `Choral 43`.

La recherche ne se limite pas aux titres. Les résultats sont classés selon leur pertinence parmi plusieurs champs :

| Correspondance | Exemple |
| --- | --- |
| Numéro exact | `25a` |
| Préfixe de numéro | `25` |
| Titre exact ou partiel | `victoire` |
| Mot entier dans le titre, puis sous-chaîne | `grand` |
| Auteur | `empaytaz` |
| Thème | `adoration` |
| Paroles (à partir de 2 caractères) | `prosternés` |

La recherche **ignore les accents** : en saisissant `benissons`, on trouve « Grand Dieu, nous te bénissons ». Les caractères `oe` et `œ` sont également traités comme équivalents. Les paroles sont intégrées à l’application dans un fichier de ressources ; elles ne sont pas téléchargées à l’ouverture d’un chant.

L’ouverture d’un cantique affiche un lecteur avec des paroles défilantes. Le bouton **À propos** (icône d’information) dans la barre supérieure ouvre un panneau inférieur redimensionnable qui présente, lorsqu’elles sont disponibles, les informations complémentaires : auteur, année, compositeur, traducteur, référence biblique, thèmes, source, historique et note de vérification. Le panneau s’ouvre à 65 % de la hauteur de l’écran et peut être redimensionné entre 30 % et 95 %, afin de ne pas masquer entièrement les paroles.

### Faciliter la lecture et le chant
Le lecteur utilise un thème sombre et permet de régler la taille des caractères des paroles. Le texte peut être sélectionné et copié (`SelectionArea`). Le bouton flottant de plein écran ouvre le **mode Louange** : un affichage noir épuré avec de grandes paroles centrées. Le défilement automatique peut être démarré ou arrêté et sa vitesse ajustée depuis cet écran. L’onglet **Plus** permet aussi de choisir la taille de texte par défaut (de 14 à 40) et la vitesse de défilement (de 5 à 50) ; ces préférences sont conservées entre les utilisations.

### Conserver et créer des chants
- **Favoris :** touchez l’étoile d’un cantique dans la liste ou le lecteur pour l’ajouter à l’onglet **Favoris** ; touchez-la de nouveau pour le retirer. La liste est enregistrée sur l’appareil. L’écran des favoris permet également d’exporter toute la liste en PDF.
- **Écrire :** créez un chant personnel avec un titre et des paroles, ainsi que des renseignements facultatifs (auteur, compositeur, traducteur, année, source, référence biblique, thèmes et historique). L’éditeur propose les boutons d’aide *Couplet*, *Refrain*, *Pont* et *Séparer une strophe*, un **Aperçu** en direct et l’enregistrement automatique du **Brouillon**. Si vous quittez l’éditeur avant d’avoir terminé, l’application propose de restaurer le brouillon. Les chants enregistrés peuvent être modifiés, partagés sous forme de texte, exportés en PDF ou supprimés. La section **Mes chants** permet de les rechercher par titre, paroles, auteur ou thème.
- **Partager :** depuis le lecteur d’un cantique ou d’un chant personnel, envoyez le titre, les paroles et les renseignements associés avec la feuille de partage du système, ou créez et partagez un PDF. Les documents PDF sont au format A4 ; les longues paroles sont réparties sur plusieurs pages.

L’application propose également l’exportation groupée en PDF de tous les favoris et de tous les chants personnels.

### Apprendre et rester en contact
L’onglet **Apprendre** intègre dans une vue Web un lecteur de cantiques externe à l’adresse `https://cantiques.yapper.fr/player/?filter=CV`. Ce lecteur est distinct du recueil hors connexion et nécessite une connexion Internet. L’onglet **Plus** comprend :

- les réglages **Taille du texte** et **Vitesse de défilement** ;
- la page **À propos**, consacrée au développeur ;
- la page **Sources**, qui répertorie les références utilisées pour les renseignements historiques ;
- l’entrée **Plus d’applications**, qui affiche une annonce « bientôt disponible » pour *Artist Notebook* ;
- l’option **Partager l’application**, qui partage un lien de recherche Google Play ;
- l’emplacement de l’assemblée, qui ouvre Google Maps, et son numéro de téléphone, qui ouvre l’application d’appel.

---

## Données des cantiques

Le catalogue intégré se trouve dans `assets/data/chants_de_victoire_hymns.json` (environ 1,5 Mo) et est déclaré dans `pubspec.yaml`. Il s’agit d’un tableau JSON composé d’objets :

```json
{
  "number": "1",
  "title": "Grand Dieu, nous te bénissons",
  "lyrics": "1. Grand Dieu, nous te bénissons,\n...",
  "isCustom": false,
  "auteur": "Henri-Louis Empaytaz (1790–1853) ...",
  "annee": "Version française traditionnellement datée de 1817 ...",
  "histoire": "« Grand Dieu, nous te bénissons » appartient à la famille du Te Deum ...",
  "compositeur": "Mélodie « Grosser Gott / Holy God, We Praise Thy Name » ...",
  "traducteur": "Adaptation française attribuée à Henri-Louis Empaytaz.",
  "source": "Cantiquest, CV n°1 ... https://cantiques.yapper.fr/CV/CV_001.html ; ...",
  "referenceBiblique": "Te Deum ; résonances avec les Psaumes ...",
  "themes": "Louange, adoration, Trinité, liturgie",
  "metadataReviewNote": "Paroles comparées à la transcription CV_001 ...",
  "lyricsReviewStatus": "...",
  "statutHistorique": "..."
}
```

Remarques sur le format :

- `number`, `title` et `lyrics` sont **obligatoires** ; les autres champs sont des chaînes facultatives.
- `number` est une chaîne de caractères afin que les variantes alphabétiques (`25a`) et les chorals (`Choral 1`) puissent utiliser le même modèle.
- Les deux champs supplémentaires de la ressource (`lyricsReviewStatus` et `statutHistorique`) ne sont **pas** lus par le modèle de l’application. Ce sont des renseignements éditoriaux conservés pour suivre la provenance des données.
- Chaque entrée comporte actuellement `auteur`, `annee`, `histoire`, `source` et `metadataReviewNote` ; le champ `themes` est présent dans 306 des 457 entrées.
- `metadataReviewNote` apparaît dans le texte partagé, mais pas dans la fiche du lecteur.

### Validation au chargement
Le chargeur (`loadHymnsFromAssets()`) vérifie strictement le fichier. En cas de problème, il déclenche une `FormatException` et l’application affiche un écran d’erreur avec le bouton **Réessayer**. Cela se produit notamment si le fichier :

- ne peut pas être lu depuis les ressources intégrées ;
- ne contient pas de JSON valide ou ne présente pas un **tableau** à la racine ;
- contient une entrée qui n’est pas un objet JSON ;
- contient un cantique dont `number`, `title` ou `lyrics` est vide ou manquant ;
- contient une valeur `isCustom` qui n’est pas booléenne ;
- contient un **numéro de cantique en double**.

Lors de l’ajout de contenu, deux vérifications sont importantes : le niveau supérieur du fichier doit être un tableau (et non `{"hymns": [...]}`) et chaque numéro doit être unique.

---

## Architecture du projet

Il s’agit d’une application Flutter pour Android et iOS. La logique de l’application se trouve actuellement principalement dans `lib/main.dart` (environ 3 600 lignes).

1. **Modèle (`Hymn`) :** une classe unique représente les chants intégrés et les chants personnels. `toJson()` et `fromJson()` conservent les renseignements facultatifs selon le même format que le fichier de ressources ; les chants personnels sont donc enregistrés sous la même structure.
2. **Chargement des données :** `allHymns` contient le catalogue en mémoire. Après son chargement, une table `_HymnSearchIndex` est construite une seule fois. Les champs indexés sont normalisés à l’avance (minuscules et accents retirés), de sorte qu’à chaque frappe seule la requête doit être normalisée.
3. **Navigation et écrans :** un écran de démarrage charge le catalogue et les préférences, puis affiche cinq onglets : **Chants, Favoris, Écrire, Apprendre et Plus**. Le lecteur, le mode Louange, la page du développeur et la page des sources s’ouvrent au-dessus de ces onglets. L’interface utilise une palette sombre avec des accents verts (`#1B5E20`) et dorés.
4. **Lecteur (`HymnReaderScreen`) :** écran utilisé pour un cantique ou un chant personnel. Il gère l’état des favoris, affiche les renseignements d’un cantique à la demande dans le panneau **À propos** (`InfoAuteurChant`) et ouvre le `WorshipModeScreen` pour la lecture plein écran. Le menu de la barre supérieure permet d’exporter le chant en TXT (feuille de partage du système) ou en PDF (`PdfGenerator`). Les chants personnels ne proposent pas l’étoile des favoris.
5. **Préférences locales :** `shared_preferences` enregistre les numéros favoris (`favorites`, liste de chaînes), les chants personnels (`customSongs`, JSON encodé), la taille de texte (`fontSize`), la vitesse de défilement (`scrollSpeed`) et le brouillon de l’onglet d’écriture (`chantWriterDraftV2`).
6. **Exportation :** le paquet `pdf` produit les documents A4, `path_provider` fournit le répertoire où enregistrer le fichier et `share_plus` ouvre la feuille de partage native.
7. **Contenu externe :** `webview_flutter` affiche la page Apprendre ; `url_launcher` ouvre les liens, la carte et l’application d’appel ; `font_awesome_flutter` fournit les icônes de réseaux sociaux de la page du développeur.

---

## Fonctionnement hors connexion

| Fonction | Connexion requise ? |
| --- | --- |
| Parcourir et lire les paroles intégrées | Non |
| Rechercher un cantique, utiliser le mode Louange et gérer les favoris | Non |
| Écrire et modifier des chants, changer les préférences de lecture | Non |
| Exporter et partager un PDF | Non (le partage dépend de l’application de destination) |
| Ouvrir la page externe de l’onglet Apprendre | **Oui** |
| Ouvrir un lien, une carte ou partager avec une autre application | Selon le service ou l’application de destination |

Les données enregistrées avec `shared_preferences` restent sur l’installation, sauf si les données de l’application ou l’appareil sont effacés. Le projet ne propose **ni connexion à un compte, ni synchronisation, ni sauvegarde et restauration**. La désinstallation de l’application entraîne la perte des chants personnels et des favoris.

---

## Installation et exécution

### Prérequis
- Le [SDK Flutter](https://docs.flutter.dev/get-started/install) et Dart `>=3.0.0 <4.0.0`.
- Pour iOS : **macOS**, Xcode 15 ou ultérieur, CocoaPods et un appareil ou simulateur sous iOS 15.0 ou ultérieur.
- Pour Android : le SDK Android et un appareil ou émulateur.

Le projet a été créé avec **Flutter 3.47.5 (canal stable)** et cible iOS 15.0.

### Commandes de base
Depuis la racine du projet :

```sh
flutter pub get
flutter devices          # vérifie qu’un appareil ou simulateur est disponible
flutter run
```

### Générer une version Android

```sh
flutter build apk              # génère un fichier APK
flutter build appbundle        # génère un paquet AAB pour le Play Store
```

Pour télécharger l’APK de la version 1.0.0, rendez-vous sur le [site officiel Chants de Victoire Historique](https://chantsdevictoirehistoirque.cybernet1819.workers.dev/).

### Générer une version iOS (macOS requis)

```sh
flutter build ios --release --no-codesign   # vérifie la compilation sans signature
open ios/Runner.xcworkspace                 # ouvre l’espace de travail pour l’archivage
```

Vous pouvez aussi lancer `flutter run` depuis un Mac lorsqu’un iPhone ou un simulateur est connecté.

> **La compilation iOS n’est pas possible sous Windows.** Le dossier `ios/` peut être modifié depuis n’importe quel système, mais Xcode et la chaîne de compilation iOS ne fonctionnent que sous macOS.

---

## Notes propres aux plateformes

### iOS
Le dossier `ios/` est un projet Flutter standard qui utilise **Swift Package Manager** pour les greffons. Il n’y a volontairement **pas de `Podfile`** : les greffons sont reliés par `Flutter/ephemeral/Packages/FlutterGeneratedPluginSwiftPackage`, référencé dans `project.pbxproj`.

| Paramètre | Valeur |
| --- | --- |
| Version minimale d’iOS | `15.0` |
| Identifiant de paquet | `com.example.chantDeVictoire` (**à modifier avant publication**) |
| Nom affiché | `Chant De Victoire` |
| Appareils pris en charge | iPhone et iPad |
| Point d’entrée Flutter | `AppDelegate` (`FlutterImplicitEngineDelegate`) et `SceneDelegate` (`FlutterSceneDelegate`) |
| Greffons enregistrés | `share_plus`, `shared_preferences_foundation`, `url_launcher_ios`, `webview_flutter_wkwebview` |

**Avant la publication sur l’App Store :**

1. Remplacez `PRODUCT_BUNDLE_IDENTIFIER` (`com.example.*`) par votre propre identifiant au format DNS inversé dans `ios/Runner.xcodeproj/project.pbxproj` (dans les trois configurations Runner).
2. Dans Xcode, définissez votre **Team** sous *Runner* → *Signing & Capabilities* et activez la signature automatique.
3. Facultatif : ajoutez `ITSAppUsesNonExemptEncryption = <false/>` dans `Info.plist` pour éviter de répondre à la question sur la conformité à l’exportation à chaque envoi. L’application utilise uniquement HTTPS standard via `webview_flutter` et `url_launcher` ; la valeur `false` convient généralement, mais vérifiez les consignes actuelles d’Apple pour votre situation.
4. La vue Web de l’onglet Apprendre charge une page HTTPS ; aucune exception `NSAppTransportSecurity` n’est donc nécessaire. Si vous chargez ultérieurement des adresses `http://`, une exception devra être configurée.

### Android
Le projet Android utilise des fichiers de compilation Kotlin DSL (`build.gradle.kts`), l’identifiant d’application `com.example.chant_de_victoire` et une activité `MainActivity` écrite en Kotlin. Avant la publication, modifiez l’identifiant d’application et le libellé dans `android/app/build.gradle.kts` et `AndroidManifest.xml`.

---

## Structure du projet

```text
chant_de_victoire/
├── lib/
│   └── main.dart                               # application : modèles, chargement, écrans et export PDF
├── assets/
│   └── data/
│       └── chants_de_victoire_hymns.json       # 457 cantiques et chorals (environ 1,5 Mo)
├── android/                                    # projet Gradle Kotlin DSL
├── ios/
│   ├── Runner/
│   │   ├── AppDelegate.swift
│   │   ├── SceneDelegate.swift
│   │   ├── Info.plist
│   │   └── Base.lproj/                         # fichiers storyboard Main et LaunchScreen
│   ├── Runner.xcodeproj/
│   └── Runner.xcworkspace/
├── pubspec.yaml
└── README.md
```

---

## Limites connues et éléments à compléter

Voici les limites et éléments provisoires visibles dans le code, à vérifier avant une diffusion publique :

- **Les coordonnées de contact de la page du développeur sont provisoires :** l’adresse e-mail et le numéro de téléphone affichent `XXX XXX XXX`.
- **Certains liens de réseaux sociaux sont génériques :** les icônes Instagram, YouTube et LinkedIn ouvrent les pages d’accueil de ces services au lieu d’un profil. Les liens WhatsApp, Facebook et TikTok pointent vers des comptes précis ; vérifiez qu’ils sont toujours valides.
- **L’option « Partager l’application »** partage une adresse de recherche Google Play, et non la fiche de l’application. Si l’application est publiée sur l’App Store, le lien dirigera les utilisateurs iOS vers Google Play.
- **L’entrée « Plus d’applications »** est provisoire et annonce *Artist Notebook* comme « bientôt disponible ».
- **Les identifiants de paquet sont `com.example.*`** sur les deux plateformes et doivent être remplacés avant publication.
- **Aucun test automatisé n’est présent.** Le dossier `test/` est vide et `ios/RunnerTests/RunnerTests.swift` ne contient que le test modèle, sans vérification réelle.
- **Les icônes de lancement de l’application ne sont pas fournies dans les ressources.** `flutter_launcher_icons` dans `pubspec.yaml` pointe vers `assets/icon/icon.png`, fichier absent. Pour générer les icônes, créez `assets/icon/icon.png`, puis lancez `dart run flutter_launcher_icons` ; sinon, les icônes Flutter par défaut sont utilisées.
- **L’encodage du fichier de cantiques doit être vérifié.** Une inspection brute de `assets/data/chants_de_victoire_hymns.json` en UTF-8 a révélé des séquences telles que `Ã©` et `â€™`. Cela peut indiquer que le fichier est encodé en Windows-1252 alors que l’application le lit en UTF-8 ; les accents pourraient alors s’afficher de façon incorrecte (`bÃ©nissons` au lieu de `bénissons`). `flutter analyze` ne détecte pas ce problème. Vérifiez le fichier en UTF-8 ou lisez le cantique 1 sur un appareil ; si le problème est confirmé, réenregistrez le fichier en UTF-8.
- **La logique de l’application est concentrée dans `lib/main.dart`.** Le fichier compte 3 751 lignes, mais sa taille dépasse le contenu utile : des blocs de classes entiers (`Hymn`, `HymnReaderScreen` et `_HymnReaderScreenState`) apparaissent deux fois, la seconde copie remplaçant la première. Une définition en double de `HymnReaderScreen` faisait échouer la compilation avec `duplicate_definition` ; elle a été supprimée afin que `flutter analyze` ne signale plus d’erreur. Le bloc `Hymn` en double et les écrans commentés restent à nettoyer. Une séparation en dossiers `models/`, `screens/`, `services/` et `widgets/` faciliterait la maintenance.
- **Les modifications du lecteur doivent être apportées au bon endroit.** Comme `main.dart` a contenu des définitions de lecteur en double, modifiez celle située près du début du fichier, dans la section `// ======================== READER ========================`, puis vérifiez qu’aucune classe en double n’a été réintroduite avec `flutter analyze --no-pub`.

---

## Sources et droits relatifs au contenu

Les paroles proviennent de la tradition des *Chants de Victoire*. L’édition de 1915 mentionnée ci-dessous est dans le domaine public dans de nombreux pays, mais les adaptations françaises modernes, les traductions et les notes éditoriales peuvent encore être protégées. Vérifiez les droits applicables aux textes et traductions que vous distribuez.

Des renseignements historiques sont associés aux cantiques. L’écran **Sources** (onglet **Plus** → **Sources**) répertorie les références utilisées pour les vérifier :

- [Chants de Victoire — texte intégral de l’édition de 1915](https://archive.org/details/chantsdevictoire00unse/page/n5/mode/2up) sur Internet Archive ;
- [Hymnary.org](https://hymnary.org), base de données consacrée à l’histoire des cantiques ;
- [Cantiquest](https://cantiquest.com) ;
- [JEMAF](https://jemaf.fr) ;
- [Chants et Hymnes Chrétiens](https://chantsethymneschretiens.blogspot.com).

Il s’agit d’une **liste de sites de référence**, et non d’un système de citations détaillées indiquant une page pour chaque cantique. Chaque entrée possède également un champ `source` où sont conservées les références propres au chant.

Avant de distribuer l’application ou son contenu, vérifiez :

- les droits relatifs aux paroles, aux traductions et aux PDF exportés ;
- l’exactitude des informations historiques du champ `histoire` par rapport à l’édition consultée ;
- la licence du code de l’application (aucun fichier `LICENSE` n’est actuellement présent).

La page du développeur présente **Br. Mbuna Kelly Glenn A.** comme fondateur et développeur. Elle décrit l’objectif du projet comme la préservation du culte, le renforcement de la discipline spirituelle et la modernisation de l’accès aux cantiques sacrés pour les croyants.

---

*Chants de Victoire Historique — les paroles de louange à portée de main.*
