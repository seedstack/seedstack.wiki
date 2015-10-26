### How can I contribute to SeedStack ?

We have a guide for this: [CONTRIBUTING.md](https://github.com/seedstack/seedstack/blob/master/CONTRIBUTING.md)

### How to create a new plugin ?

See the [Nuun documentation](http://github.com/nuun-io/kernel/wiki).

### What are the package name conventions ?

The package name conventions are the following. 

- All the API in a module should be under a package named
`org.seedstack.modulename` for an addons or `org.seedstack.seed.modulename` for a Seed module (same thing for the business framework).
- If an SPI is provider, it should be placed in a package `org.seedstack.modulename.spi`.

- All the internal classes should be under `org.seedstack.modulename.internal`. The internal package should be as flat as possible. These classes will be hidden in Java 9 for now they should use the package visibility.

- It is possible to expose "beta" SPI to other modules in a package `org.seedstack.modulename.internal.spi`. These classes are not subject to backward compatibility, so this practice should be avoided when possible. 

- A package `org.seedstack.seed.modulename.utils` can also be used when necessary. But should be avoided when possible.

```ini
org.seedstack.modulename
org.seedstack.modulename.spi
org.seedstack.modulename.internal
org.seedstack.modulename.internal.spi
```

> If you are build an addons which is not part of the seedstack distribution replace the prefix `org.seedstack` by your own. But the conventions stay the same.

### Error with `license-maven-plugin`, how can I fix it ?

- Usually it's because you **forget to add the license header** in your file. In this case run this command:

```shell
mvn license:format
```

- But it can also be caused by **dependency with forbidden license**. In this case try to avoid to include the problematic dependency or come ask us on IRC at #seedstack-dev.

- If the problem correspond to a project which use the SeedStack parent but which is not destined to be published, you can disable the license check by adding the following config to your pom.

```xml
<build>
    <pluginManagement>
        <plugins>
           <plugin>
               <groupId>com.mycila</groupId>
               <artifactId>license-maven-plugin</artifactId>
               <executions>
                   <execution>
                       <id>check-license-header</id>
                       <phase>none</phase>
                   </execution>
                </executions>
            </plugin>
        </plugins>
    </pluginManagement>
</build>
```