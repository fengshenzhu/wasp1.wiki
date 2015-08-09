You can set retry policy for each call by using request interceptor

```java
  RequestInterceptor interceptor = new SimpleInterceptor() {
      @Override
      public WaspRetryPolicy getRetryPolicy() {
          return new WaspRetryPolicy(45000, 3, 1.5f);
      }                                                      
  }
```

You can use annotation to add specific policy for the specific calls. Annotation always override the request interceptor if both are used at the same time

```java
    @RetryPolicy(timeout = 10000)
    @GET("/users")
    void fetchUsers(
          Callback<List<User>> callback
    );
```