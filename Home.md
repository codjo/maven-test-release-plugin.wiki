{excerpt}
Plugin permettant de lancer les test-release.{excerpt}

## Goals
<u>Liste des goals</u> :
* test-release:start-server \[[-Dspawn=false\]] : Lance le serveur dans un process separe (sauf avec l'option -Dspawn=false)
* test-release:stop-server : Stoppe le serveur
* test-release:run execute les tests release
* test-release:deliver-batch : Deploiement du batch (obligatoire avant 'run')
* test-release:deliver-server : Deploiement du server (obligatoire avant 'run')

<u>Couverture de test</u>:
Pour activer la couverture de code par les test-release, il suffit d'ajouter à la ligne de commande la property suivante ```-Dcoverage=true```
{noformat}
mvn clean install -Dprocess=integration -Dcoverage=true
{noformat}

## Configuration
Il est nécessaire de configurer le plugin dans le pom du module release-test de l'application.

|| attribut || description
| serverMainClass | classe contenant le ```main``` du serveur
| localServerJvmArgs | arguments pour la jvm du serveur en mode ```local```
| server | binaire contenant le serveur 
| [[#includeTestResources]] | fichiers à déployer sur le serveur pour les tests
| sleepAfterLocalStart | Temps d'attente après le démarrage du serveur en mode ```local``` (par défaut 0)
| waitTimeBeforeCheckStatus | Temps d'attente avant de verifer le statut du serveur en mode ```remote``` (par défaut 3 sec)


<u>Exemple</u> :
```
<plugin>
  <groupId>com.agf.maven.mojo</groupId>
  <artifactId>maven-test-release-plugin</artifactId>
  <configuration>
    <serverMainClass>${serverMainClass}</serverMainClass>
    <localServerJvmArgs>-Xmx1024m</localServerJvmArgs>
    <server>
      <groupId>com.agf.sam</groupId>
      <artifactId>sam-server</artifactId>
      <classifier>assembly</classifier>
    </server>
    <includeTestResources>
      <include>
        <file>${localKeyFilePath}</file>
        <output>${outputKeyFilePath}</output>
      </include>
      <include>
        <file>${localKeyFilePath}</file>
      </include>
    </includeTestResources>
  </configuration>
</plugin>
```

{anchor:includeTestResources}
### IncludeTestResources
|| attribut || description
| include | déclare une ressource à déployer
| file | le fichier local à déployer
| output | le chemin de destination (optionnel).
S'il n'est pas spécifié, il prendra pour valeur windowsApplicationDirectory ou unixApplicationDirectory |


## Changelog
