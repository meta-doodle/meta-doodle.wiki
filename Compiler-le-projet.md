# Compiler le projet

Le projet a été généré pour utiliser Gradle.

Pas besoin d'avoir installé `Gradle` au prélable, il sera téléchargé via le wrapper et utilisé via `gradlew`.

Vous avez besoin du plugin Eclipse `Buildship Gradle Integration 3.0` qui est normalement installé de base avec `Eclipse IDE for Java Developers`.

Pour utiliser le projet sous Eclipse, il est conseillé de de le compiler avant.
Pour cela, ouvrir une console et se placer dans le dossier `Xtext`.

Je conseille d'utiliser `gradlew`.

Dans la console taper la commande suivante :

**Sur Windows** (powershell)

    .\gradlew.bat build

**Sur Linux**

    ./gradlew build

Pour plus d'information sur les [`task`](https://docs.gradle.org/current/userguide/java_plugin.html) :

[![Tasks](https://docs.gradle.org/current/userguide/img/javaPluginTasks.png)](https://docs.gradle.org/current/userguide/img/javaPluginTasks.png)

# Importer le projet sur Eclipse

Pour importer le projet sur Eclipse : `File -> Import... -> Gradle -> Existing Gradle Project -> Browse... -> "PATH TO Xtext"` et cliquez sur `Finish`.

Il y aura alors 4 projets importés sur Eclipse.

    org.xtext.metadoodle
    org.xtext.metadoodle.ide
    org.xtext.metadoodle.tests
    Xtext

# Mettre à jour les projets sur Eclipse

Si vous mettez à jour le code (langage ou autre), il est préférable de faire `build` via `gradlew` et ensuite rafraîchir les projets sur Eclipse.

Pour rafraîchir correctement les projets sur Eclipse après un `build` : 

    Clique droit sur le projet -> Refresh

Et ensuite

    Clique droit sur le projet -> Gradle -> Refresh Gradle Project