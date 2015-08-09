One of them most powerful feature of wasp, you can easily mock your network calls by using mock annotation.

**@Mock** Uses auto generate feature mock regarding to your response type

```java
    @Mock
    @GET("/user")
    void fetchUser(
          Callback<User> callback
    );
```
**@Mock(path="users.json") :** Uses local file to generate mock. Local files must be under assets folder. This will return a response with the generated content by given path, with the status code 200
```java
    @Mock(path="user.json")
    @GET("/user")
    void fetchUser(
          Callback<User> callback
    );
```
**@Mock(statusCode=404) :** Returns a fail response with status code 404
```java
    @Mock(statusCode=404)
    @GET("/user")
    void fetchUser(
          Callback<User> callback
    );
```
**@Mock(statusCode=201) :** Returns a success with the status code 201 and auto generated response
```java
    @Mock(statusCode=201)
    @GET("/user")
    void fetchUser(
         Callback<User> callback
    );
```