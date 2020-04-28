# Bedwars API

## Maven repository
```xml
<repositories>
  <repository>
    <id>mtorus-repo</id>
    <url>https://jenkins.mtorus.cz/plugin/repository/everything/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>org.screamingsandals.bedwars</groupId>
    <artifactId>BedWars-API</artifactId>
    <version><!-- Bedwars version here --></version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

## Hooking into API
```java
import org.screamingsandals.bedwars.api.BedwarsAPI;

...
BedwarsAPI api = BedwarsAPI.getInstance();
...

```

## JAVADOC: https://docs.screamingsandals.org/bedwars/apidocs/