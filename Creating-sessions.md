## Paladins Instance
In order to create a session, we will first have to create a session of the Paladins class. This class is singleton and once a session is created the credentials cannot be modified.
```java
Paladins paladins = new PaladinsBuilder()
        .setAuthKey("YOUR API TOKEN")
        .setDevId(0000) //DEV ID
        .build();
        // Or
Paladins paladins = Paladins.getInstance()
         .setAuthKey("YOUR API TOKEN")
         .setDevId(0000);
```

### Create a session
A request will only count after the `APIRequest<>()#get()` method is called.
```java
[....]
APIRequest<Session> request = paladins.createSession();
Session session = request.get();
session.setOnValidating(System.out::println);
```
### Resume Session
It is possible to recover a session if your application needs to restart, you can recover a session using the `#resumeSession();` method.
Remembering that if the session is invalid, an exception will be thrown.

A session can only be recovered using the same credentials that were used to create it, it is not possible to use a session without the original credentials.
```java
[....]
APIRequest<Session> request = paladins.resumeSession("SESSION_ID");
Session session = request.get();
```

#### Test Session
If you want to test a session, you can use the `Paladins.testSession("SESSION_ID")` method.

