Easily get Observable<T> as a response. Define your response object type as Observable<T> and wasp will create an observable in the background and return it.

Rx is optional, to be able to use, add reactive library in your dependencies.

```groovy
compile 'io.reactivex:rxandroid:1.0.0'
```
Define your response type as Observable.

```java
interface Service {
  @GET("/")
  Observable<User> getUser();
}
```
Get response as observable
```java
service.getUser()
    .subscribeOn(Schedulers.io())
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe(observer);
```