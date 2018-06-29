# Loop
The [Looper](../blob/master/org.nibiru.async.core/src/main/java/org/nibiru/async/core/api/loop/Looper.java) interface represents a component that can post tasks to be executed at the end of the UI loop. It should be used to ensure that logic is executed on UI thread.

Typically, you will inject it so a platform-specific implementation is provided:

```
public class LooperExample {
    private final Looper looper;

    @Inject
    public LooperExample(Looper looper) {
        this.looper = checkNotNull(looper);
    }

    public void doSomething() {
        looper.post(() -> doSomethingOnUiThread("Hi1"));
    }

    private void doSomethingOnUiThread(String data) {
        //...
    }
}
```
