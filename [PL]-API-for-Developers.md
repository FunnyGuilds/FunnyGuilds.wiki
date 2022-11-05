> Info: FunnyGuilds API Nightly 4.10.2

## FunnyGuilds API
#### Repository (Maven or Gradle)
```xml
<repository>
  <id>panda-repository</id>
  <url>https://repo.panda-lang.org/releases</url>
</repository>
```
```groovy
maven { url "https://repo.panda-lang.org/releases" }
```
#### Dependencies (Maven or Gradle)
```xml
<dependency>
  <groupId>net.dzikoysk.funnyguilds</groupId>
  <artifactId>plugin</artifactId>
  <version>4.10.2</version>
  <scope>provided</scope>
</dependency>
```
```groovy
compileOnly "net.dzikoysk.funnyguilds:plugin:4.10.2"
```
---
#### FunnyGuilds
Główna instancja pluginu. Powinna zostać pobrana tylko raz np.:
```java
public class MyPlugin extends JavaPlugin {

    private FunnyGuilds funnyGuilds;
    
    @Override
    public void onEnable() {
        funnyGuilds = FunnyGuilds.getInstance();
    }
    
}
```
---
### User
Dostępne metody pobierania użytkownika:  
`UserManager#findByName(String)`  
`UserManager#findByPlayer(Player)`  
`UserManager#findByUuid(UUID)`  
<br>
Przykład użycia:  
```java
UserManager userManager = funnyGuilds.getUserManager();
Option<User> userOption = userManager.findByName("PlayerName");

if (userOption.isPresent()) {
    User user = userOption.get();
}
```
---
### Guild
Dostępne metody pobierania gildii:  
`GuildManager#findByName(String)`  
`GuildManager#findByTag(String)`  
`GuildManager#findByUuid(UUID)`  
`User#getGuild()`
<br>

Przykład użycia:  
```java
GuildManager guildManager = funnyGuilds.getGuildManager();
Option<Guild> guildOption = guildManager.findByTag("TAG");

if (guildOption.isPresent()) {
    Guild guild = guildOption.get();
}
```
```java
Option<Guild> guildOption = user.getGuild();

if (guildOption.isPresent()) {
    Guild guild = guildOption.get();
}
```
---
### Nasłuchiwanie wydarzeń
Wydarzenia związane ze:
- Zmianami rankingu: [net/dzikoysk/funnyguilds/event/rank](https://github.com/FunnyGuilds/FunnyGuilds/tree/master/plugin/src/main/java/net/dzikoysk/funnyguilds/event/rank)
- Gildiami: [net/dzikoysk/funnyguilds/event/guild](https://github.com/FunnyGuilds/FunnyGuilds/tree/master/plugin/src/main/java/net/dzikoysk/funnyguilds/event/guild)
- Członkami gildii: [net/dzikoysk/funnyguilds/event/guild/member](https://github.com/FunnyGuilds/FunnyGuilds/tree/master/plugin/src/main/java/net/dzikoysk/funnyguilds/event/guild/member)
- Sojuszami: [net/dzikoysk/funnyguilds/event/guild/ally](https://github.com/FunnyGuilds/FunnyGuilds/tree/master/plugin/src/main/java/net/dzikoysk/funnyguilds/event/guild/ally)
<br>

Przykład z `GuildDeleteEvent`

```java
public class GuildDeleteListener implements Listener {

    @EventHandler
    public void onGuildDelete(GuildDeleteEvent event) {
        Guild guild = event.getGuild();
        User doer = event.getDoer();
        FunnyEvent.EventCause eventCause = event.getEventCause();

    }
    
}
```
rejestracja w metodzie `onEnable()`
```java
@Override
public void onEnable() {
    this.getServer().getPluginManager().registerEvents(new GuildDeleteListener(), this);
}
```
