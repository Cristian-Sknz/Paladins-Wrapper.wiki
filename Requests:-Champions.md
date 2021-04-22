## <img src="https://i.imgur.com/upEy5T5.png" alt="Ousu!" width="30"/> Champions

### All Champions
Champion requests are very simple.
```java
Session session = paladins.getSessions().get(0);
EndPoint endpoint = session.getEndPoint();
Champions champions = endpoint.getChampions(Language.English).get();
```
> After making a request for champions, they will be saved in [PaladinsStorage](https://github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/storage/PaladinsStorage.java) so that the next requests are not counted. <br>This is done because you will always receive the same responses for that request
### Specific Champion
This method is used to request a specific champion by Id or name. This endpoint does not exist in the official API, it is made using the getChampions() method.
```java
Session session = paladins.getSessions().get(0);
EndPoint endpoint = session.getEndPoint();
Champion champions = endpoint.getChampion(2404, Language.English).get(); //Ash :3
                //or endpoint.getChampion("Ash", Language.English).get();
```
> If the champion does not exist, a [ChampionException](https://github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/exceptions/ChampionException.java) will be thrown.

> You can use the [ChampionReference](https://github.com/Cristian-Sknz/Paladins-Wrapper/blob/master/src/main/java/me/skiincraft/api/paladins/util/ChampionReference.java) class as a reference:
```java
endpoint.getChampion(ChampionReference.Ash, Language.English).get();
```


This method would be the same as:
```java
[...]
long id = 2404;
Champion champion = endpoint.getChampions(Language.English).get()
        .getAsStream()
        .filter(ch -> ch.getId() == id)
        .findFirst()
        .orElse(null);
```