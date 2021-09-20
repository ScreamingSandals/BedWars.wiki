# Bedwars API

## Maven repository
```xml
<repositories>
  <repository>
    <id>screaming-repo</id>
    <url>https://repo.screamingsandals.org/</url>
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

## JAVADOC (0.3.x): https://jd.screamingsandals.org/BedWars-parent/BedWars-API/