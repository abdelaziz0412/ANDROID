# Travaux pratiques Android

Application Android ecrite en **Kotlin** avec des layouts **XML**. Elle rassemble plusieurs travaux pratiques dans une interface unique, accessible depuis le menu principal.

## Fonctionnalites

- Navigation entre les travaux pratiques par Intent
- Formulaire d'inscription avec validation des champs
- Transmission de donnees entre activites
- Affichage des groupes avec `BaseAdapter`
- Catalogue avec `RecyclerView`
- Indicateur de progression personnalise avec `Canvas`
- Sauvegarde locale avec `SharedPreferences` et fichiers internes
- Preservation de l'etat lors d'une rotation d'ecran

## Travaux pratiques

| TP | Fonctionnalite |
| --- | --- |
| TP04 | Carte etudiante affichant le nom et la classe |
| TP05 | Tableau de bord avec plusieurs types de layouts |
| TP06 | Navigation entre les activites |
| TP08 | Inscription avec validation et dialogue recapitulatif |
| TP09 | Profil etudiant transmis entre deux activites |
| TP10 | Liste de groupes avec un `BaseAdapter` |
| TP11 | Catalogue de produits avec `RecyclerView` |
| TP12 | Profil utilisateur avec composants Material |
| TP13 | Barre de progression personnalisee |
| TP14 | Carnet personnel avec stockage local |

Les TP01, TP02 et TP03 sont des exercices Kotlin en console. Ils restent actuellement sans bouton actif dans l'application.

## Technologies

- Kotlin
- XML
- Android SDK
- Gradle Kotlin DSL
- AndroidX
- Material Components

## Prerequis

- Android Studio avec Android SDK 37
- JDK 11 ou version compatible
- Emulateur Android ou appareil physique
- Android 7.0 (API 24) minimum

## Installation

1. Cloner le projet :

   ```powershell
   git clone https://github.com/abdelaziz0412/ANDROID.git
   cd ANDROID
   ```

2. Ouvrir le dossier dans Android Studio.
3. Attendre la synchronisation Gradle.
4. Connecter un appareil ou lancer un emulateur.
5. Selectionner la configuration `app`, puis cliquer sur **Run**.

## Compilation

Depuis PowerShell, a la racine du projet :

```powershell
.\gradlew.bat :app:assembleDebug
```

Executer les tests unitaires :

```powershell
.\gradlew.bat :app:testDebugUnitTest
```

Sous macOS ou Linux :

```bash
./gradlew :app:assembleDebug
./gradlew :app:testDebugUnitTest
```

## Structure du projet

```text
app/
  src/main/
    java/com/example/tp04/   Activites, adaptateurs et vues personnalisees
    res/layout/              Interfaces XML
    res/values/              Couleurs, textes, themes et styles
  src/test/                  Tests unitaires JVM
  src/androidTest/           Tests instrumentes
```

## Auteur

- Abdelaziz

## Licence

Aucune licence n'est actuellement definie pour ce projet.
