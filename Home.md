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
    <groupId>misat11.bw</groupId>
    <artifactId>BedWars-API</artifactId>
    <version>1.0</version>
    <scope>provided</scope>
  </dependency>
</dependencies>
```

## Hooking into API
```java
import misat11.bw.api.BedwarsAPI;

...
BedwarsAPI api = this.getServer().getServicesManager().load(BedwarsAPI.class);
...

```