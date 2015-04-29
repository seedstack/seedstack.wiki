### How can I contribute to SeedStack ?

We have a guide for this: [CONTRIBUTING.md](https://github.com/seedstack/seedstack/blob/master/CONTRIBUTING.md)

### I wan't to add a new Plugin but I don't know how to ?

See the [Nuun documentation](http://github.com/nuun-io/kernel/wiki).

### My build fails because of `license-maven-plugin` how can I fix it ?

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
        <version>${mycila.license-maven-plugin.version}</version>
        <configuration>
          <excludes>
            <exclude>**/**</exclude>
          </excludes>
          <strictCheck>false</strictCheck>
        </configuration>
      </plugin>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>license-maven-plugin</artifactId>
        <version>${codehaus.license-maven-plugin.version}</version>
        <configuration>
          <failIfWarning>false</failIfWarning>
        </configuration>
      </plugin>
    </plugins>
  </pluginManagement>
</build>
```