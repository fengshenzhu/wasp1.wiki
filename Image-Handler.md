With wasp, you can also download and display the images. Wasp provides a good solution for flickering as well.
```java
    Wasp.Image
        .from("url")
        .setDefault(R.id.image)
        .setError(R.id.image)
        .to(imageView)
        .load();
```
