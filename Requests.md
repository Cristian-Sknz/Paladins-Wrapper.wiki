# Requests
Most Paladins-Wrapper requests work the same, after a session is created you will have access to an Endpoint. With this endpoint it will be possible to make all requests listed in the API for Paladins.
## APIRequest class
The APIRequest Class was created in order to facilitate the deserialization of responses in Json. It also serves as a way to prevent Requests from being made without a consent.
> There are implementations of this class like DefaultAPIRequest and FakeAPIRequest, but I will not go into details.
```java 
APIRequest<Object> request = [...]
System.out.println(request.code()); // -1
Object result = request.get();
System.out.println(request.code()); // 200
```
If a request has not been completed, the #code() method will return -1
