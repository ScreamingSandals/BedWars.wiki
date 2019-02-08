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

## Events

### BedwarsGameEndEvent - called when game ends

### BedwarsGameStartedEvent - called when game starts

### BedwarsGameStartEvent (Cancellable) - called before game starts

### BedwarsOpenShopEvent (Cancellable) - called when someone open shop

### BedwarsOpenTeamSelectionEvent (Cancellable) - called when someone open team slection menu

### BedwarsPlayerJoinedEvent - called when player joined the game

### BedwarsPlayerJoinEvent (Cancellable) - called when player want to join to game

### BedwarsPlayerJoinTeamEvent (Cancellable) - called when someone want to join to team

### BedwarsPlayerKilledEvent - called when player killed

### BedwarsPlayerLeaveEvent - called when somone left the game

### BedwarsPostRebuildingEvent - called after arena rebuild

### BedwarsPreRebuildingEvent - called before arena rebuild

### BedwarsResourceSpawnEvent (Cancellable) - called when resource should be spawned

### BedwarsTargetBlockDestroyedEvent - called when someone broke a bed

### BedwarsTeamChestOpenEvent (Cancellable) - called when someone open team chest (ender chest)