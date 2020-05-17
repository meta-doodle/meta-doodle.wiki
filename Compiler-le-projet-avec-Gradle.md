# Compiler le projet

Le projet a été généré pour utiliser Gradle.

Pas besoin d'avoir installé `Gradle` au préalable, il sera téléchargé via le wrapper et utilisé via `gradlew`.

Vous avez besoin du plugin Eclipse `Buildship Gradle Integration 3.0` qui est normalement installé de base avec `Eclipse IDE for Java Developers`.

Avoir la version 11 de Java est impératif (JAVA_HOME doit être sur la version 11).

Pour utiliser le projet sous Eclipse, il est conseillé de le compiler avant.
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

Maintenant que ces 4 projets sont importés, il va falloir importer les projets `ui`. Ils ne sont pas encore compatibles avec Gradle donc pour ce faire : `File -> Import... -> General -> Projets from Folder or Archive -> Directory -> "PROJET UI"` et cliquez sur `Finish`.

Faites l'opération pour `org.xtext.metadoodle.ui`et `org.xtext.metadoodle.ui.tests`.

# Mettre à jour les projets sur Eclipse

Si vous mettez à jour le code (langage ou autre), il est préférable de faire `build` via `gradlew` et ensuite rafraîchir les projets sur Eclipse.

Pour rafraîchir correctement les projets sur Eclipse après un `build` : 

    Clique droit sur le projet -> Refresh

Et ensuite

    Clique droit sur le projet -> Gradle -> Refresh Gradle Project

# Utiliser le plugin lié au langage

Avant de pouvoir tester le langage, il vous faut générer les classes Java associé a ce langage. Pour cela, il faut clic droit sur le fichier contenant la grammaire du langage d'extension ``.xtext`` dans le package ``org.xtext.metadoodle.src``, et lancer ``Generate Xtext Artifacts``. Alternativement, vous pouvez lancer le fichier ``GenerateMDL.mwe2``.

Si vous voulez tester le plugin (auto-complétion, ...), allez dans `Run -> Run Configurations... -> Eclipse Application -> Launch Runtime Eclipse` et cliquez sur `Run`.

Une nouvelle fenêtre Eclipse va alors s'ouvrir.
Créez un nouveau projet Java et y créer un nouveau fichier (clique droit sur `src` et `New -> File`) avec l'extension `.mdl`, par exemple `test.mdl`. Là, Eclipse va vous demander de changer en projet Xtext, lui dire oui.