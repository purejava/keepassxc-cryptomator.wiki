# Usage
keepassxc-cryptomator is a plugin that extends the functionality of Cryptomator. With this plugin configured, Cryptomator can use a KeePassXC database as a backend to store and retrieve passwords for vaults:

<img src="https://user-images.githubusercontent.com/1822238/120931296-3eebf080-c6f1-11eb-8bec-76d05a298ed6.png" width="490" height="382">

# Development status
The plugin is not yet feature complete. The current development status can be found in the according [project](https://github.com/purejava/keepassxc-cryptomator/projects/1).

# Releases
Updated development versions of keepassxc-cryptomator are published as releases in [this GitHub repository](https://github.com/purejava/keepassxc-cryptomator/releases).

Below each release, there is as zip-file called `libs-archive.zip` that contains the ready-to-use plugin.

# Internals
The plugin is implemented as a drop-in that consists of a couple of jar files:
```txt
[INFO] -----------------< org.purejava:keepassxc-cryptomator >-----------------
[INFO] Building keepassxc-cryptomator 0.0.1-SNAPSHOT
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- maven-dependency-plugin:2.8:tree (default-cli) @ keepassxc-cryptomator ---
[INFO] org.purejava:keepassxc-cryptomator:jar:0.0.1-SNAPSHOT
[INFO] +- org.purejava:keepassxc-proxy-access:jar:0.0.3:compile
[INFO] |  +- org.purejava:tweetnacl-java:jar:1.1.2:compile
[INFO] |  +- com.kohlschutter.junixsocket:junixsocket-core:jar:2.3.3:compile
[INFO] |  |  +- com.kohlschutter.junixsocket:junixsocket-native-common:jar:2.3.3:compile
[INFO] |  |  \- com.kohlschutter.junixsocket:junixsocket-common:jar:2.3.3:compile
[INFO] |  +- org.json:json:jar:20201115:compile
```

These jar files contained in the `libs-archive.zip` file just need to be copied to Cryptomator which enables and configures the plugin for Cryptomator. The steps for different environments are described below.

## Development
When Cryptomator has been compiled via the CLI with `mvn clean install`, a `target/libs` folder gets created.
The `libs-archive.zip` file just needs to be extracted within the `target/libs` folder and your are good to go.

Just start the according launcher-script that is right for your operating system.