# <img src="https://i.imgur.com/KXOe0hx.png" width="40">Players
There are many things about the players that you can request, such as [Account Information](github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/entity/player/Player.java), [Status](https://github.com/Cristian-Sknz/Paladins-Wrapper/blob/d5f4da74494f1dca909fa773fb1f1d5c5d8f087e/src/main/java/me/skiincraft/api/paladins/objects/player/PlayerStatus.java), [Friends](github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/entity/other/Friend.java), [Decks](github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/entity/player/Loadout.java) and [Champions](github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/entity/player/PlayerChampion.java) that the player plays.
It is also possible to get the starting history of this player, but it will be covered on another page of the [wiki](https://github.com/Cristian-Sknz/Paladins-Wrapper/wiki/Requests:-Matchs).

### :mag: Search Player
You can search for players by Nickname and can filter by platform.
<br> I recommend that you use Search Player if you want to find a specific player.
```java
// [...]
EndPoint endpoint = session.getEndPoint();
SearchPlayers result = endpoint.searchPlayer("frzgod", Platform.PC).get();
// If you leave the 'Platform' parameter null, no platform will be filtered.
```
> When searching for a player you get a collection, with all players who have the same or similar nickname.

### 🖥️ Player Informations
It is possible to get information about a player using his Id or Nickname.
There are some disadvantages to using this method without the `#searchPlayers(String, Platform)`
```java
// [...]
EndPoint endpoint = session.getEndPoint();
Player player = endpoint.getPlayer("frzgod").get(); //Nickname or Id
//or
Player player = endpoint.getPlayer("frzgod", Platform.Steam).get(); // only nickname
```
> The disadvantage is that you will have to know exactly which Sub-Platform the player is playing on, `Platform.PC` or `Platform.Console` do not work in this method. If the platform is not specified, it will find the first player that appears, causing it not to find the exact player.
<br>_PC has 4 sub-platforms: `Platform.HiRez`, `Platform.Steam`, `Platform.Discord`, `Platform.EpicGames`;_

### 🟢 Player Status
Shows the status of the player, whether he is online (In the lobby or Champion Selection) or in game;
```java
// [...]
EndPoint endpoint = session.getEndPoint();
PlayerStatus status = endpoint.getPlayerStatus("frzgod").get(); //Nickname or Id
System.out.println(status.isInMatch() ? status.getMatchId() : "This player is not in the match");
```
### 🤝 Friends
You get a collection of friends that the player has.
Friends with the private profile will not appear correctly.
```java
// [...]
EndPoint endpoint = session.getEndPoint();
Friends friends = endpoint.getFriends(1384423).get(); //Only Id
```
### 🎟️ Loadouts/Decks
You get a collection of loadouts that the player has.
```java
// [...]
EndPoint endpoint = session.getEndPoint();
Loadouts loadouts = endpoint.getLoadouts(1384423, Language.English).get(); //Only Id
```
### <img src="https://i.imgur.com/upEy5T5.png" width="25"> Player Champions 
There are 2 methods to get information about the champions the player has played:
When making a request you receive a collection with all the champions played by this player.
> `getQueueStatus(long, Queue)` you need to specify which game mode you want the information to be.

> `getPlayerChampions(long)` which takes the total of all the information.
```java
// [...]
EndPoint endpoint = session.getEndPoint();
QueueChampions queueChampions = endpoint.getQueueStatus(1384423, Queue.Live_Competitive_Keyboard).get(); //Only Id
```
```java
// [...]
EndPoint endpoint = session.getEndPoint();
PlayerChampions queueChampions = endpoint.getPlayerChampions(1384423).get(); //Only Id
```
[`QueueChampion`](https://github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/entity/player/QueueChampion.java) extends [`PlayerChampion`](https://github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/entity/player/PlayerChampion.java) class, [`QueueChampions`](https://github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/entity/player/QueueChampion.java) contains less values than [`PlayerChampion`](https://github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/entity/player/PlayerChampion.java) for this reason that another implementation is needed.
