You can use different endpoint url for some network calls, it will override the base url.

```java
    @EndPoint("http://www.google.com")
    @GET("/users")
    void fetchUsers(
          Callback<List<User>> callback
    );
```
