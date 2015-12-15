Plugin allowing to launch release tests.

## Goals
<u>List of goals</u> :
* test-release:start-server [-Dspawn=false] : Launch the server in a separate process (except when the option -Dspawn=false is used)
* test-release:stop-server : Stop the server
* test-release:run [-Dtest=_path_to_test_file_or_directory_] : Execute release tests
* test-release:deliver-batch : Deploy the batch (required before 'run')
* test-release:deliver-server : Deploy the server (required before 'run')

<u>Test coverage</u>:
To activate code coverage for release tests, you have to add ```-Dcoverage=true``` to the command line.

```sh
mvn clean install -Dprocess=integration -Dcoverage=true
```

## Configuration
The plugin must be configured in application release-test's pom.

Attribute | Description
---------|------------
serverMainClass | Main class for the server.
localServerJvmArgs | JVM arguments for the server in ```local``` mode.
server | Server binary.
[includeTestResources](#includetestresources) | Files to deploy on the server for tests
sleepAfterLocalStart | Wait delay after the server startup in ```local``` mode (0 by default)
waitTimeBeforeCheckStatus | Wait delay before verification of the server status in ```remote``` mode (3 seconds by default)
sshPort | ssh port used to connect to the server
timeout | global release test timeout in milliseconds or in litteral formats like ```2 hours 3 minutes```, ```2h 3m``` or ```2h3m```

<u>Example</u> :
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
    <timeout>2 hours 3 minutes</timeout>
  </configuration>
</plugin>
```

### IncludeTestResources
Attribute | Description
---------|------------
include | Declare a resource to deploy
file | The local file to deploy
output | The target path (optional).<br/>When it's not specified, ```windowsApplicationDirectory``` or ```unixApplicationDirectory``` will be used as default.


## Changelog

