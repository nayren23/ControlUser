# ControlUser

Application Android de gestion de profils utilisateur, réalisée en Java dans le cadre d'un exercice universitaire.

L'application permet de saisir les informations d'un utilisateur (nom, prénom, adresse et numéro de téléphone), d'associer une photo, puis d'enregistrer le profil localement. Une autre vue affiche la liste des utilisateurs enregistrés ; la sélection d'un utilisateur ouvre une page présentant ses informations et sa photo.

Les données sont stockées sur l'appareil dans une base SQLite, tandis que les images sont enregistrées dans le stockage interne de l'application.

## Technologies

- Java
- Android SDK (compile SDK 33, min SDK 21)
- Android Studio et Gradle
- AndroidX AppCompat
- Material Components et ConstraintLayout
- SQLite (`SQLiteOpenHelper`)
- JUnit et Espresso pour les tests du projet

## Organisation du code

Les principales classes se trouvent dans `app/src/main/java/` :

- `com/example/controluser/MainActivity.java` : formulaire de saisie et enregistrement d'un profil ;
- `com/example/controluser/VisualisationUserActivity.java` : liste des utilisateurs enregistrés ;
- `com/example/controluser/InfoUserActivity.java` : affichage détaillé d'un utilisateur ;
- `modele/User.java` : modèle de données d'un utilisateur ;
- `BDD/DatabaseUser.java` : création et accès à la base SQLite.

## Ouvrir le projet

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/nayren23/ControlUser.git
   ```

2. Ouvrir le dossier du dépôt dans Android Studio.
3. Laisser Android Studio synchroniser le projet Gradle.
4. Lancer l'application sur un émulateur ou un appareil Android compatible.

Un JDK et les composants Android SDK demandés par la configuration Gradle doivent être installés dans l'environnement de développement.

## Compiler et tester

Depuis la racine du dépôt, avec un environnement Android SDK correctement configuré :

```bash
# Linux / macOS
./gradlew assembleDebug
./gradlew test
```

Sous Windows, utiliser `gradlew.bat` à la place de `./gradlew`.

## À propos des données

Ce projet est un exercice local. Il manipule des informations de profil et de contact ; il ne doit pas être utilisé pour stocker les données personnelles de personnes réelles. Les mécanismes présents ne constituent pas une solution de gestion de comptes destinée à être exposée en production.

## État du projet

Exercice universitaire terminé. Le dépôt est conservé comme archive du travail réalisé et n'est plus maintenu.
