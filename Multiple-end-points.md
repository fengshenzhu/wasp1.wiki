You can add different end point url for some network calls, it will override the base url.

```java
    @EndPoint("http://www.google.com")
    @GET("/users")
    void fetchUsers(
          Callback<List<User>> callback
    );
```
