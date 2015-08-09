You can set your custom http stack instead of default. Default is OkHttp.

```java
  GitHubService service = new Wasp.Builder(this)    
        .setEndpoint("https://api.github.com")   
        .setHttpStack(new YourHttpStack());       
        .build()                        
        .create(MyService.class);   
```

Implement WaspHttpStack interface and pass it to Wasp