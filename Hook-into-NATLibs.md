![Sonatype Nexus (Releases)](https://img.shields.io/nexus/r/net.natroutter/NATLibs?server=https%3A%2F%2Fhub.nat.gg%2Fnexus%2F&style=for-the-badge&label=Version)

First of all you need to add this maven repository and dependency  
Then you can look examples from this wiki or read Javadoc [here](https://hub.nat.gg/javadoc/latest.php?project=natlibs)

### Maven Repository:
````xml
<repository>
    <id>NAT-Software</id>
    <url>https://hub.nat.gg/nexus/repository/NAT-Software/</url>
</repository>
````

### Maven Dependency:
Replace `{VERSION}` with the version listed at the top of this page.
````xml
<dependency>
    <groupId>net.natroutter</groupId>
    <artifactId>NATLibs</artifactId>
    <version>{VERSION}</version>
    <scope>provided</scope>
</dependency>
````
### Add dependency to your plugin.yml
````yaml
name: ExamplePlugin
version: 1.0
author: your_name
main: your.main.path.here
depend: [NATLibs]
````