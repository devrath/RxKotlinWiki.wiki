## `Observation`
* Side effects are something that helps us to perform some action between operations.
* They do not affect the emission itself

#### **`Code`**
```kotlin
    private val subscriptions = CompositeDisposable()

    val observable = Observable.never<Any>()

    fun demo() {

        observable.doOnSubscribe {
            println(it.isDisposed)
        }.doOnDispose {
            println("Action on dispose")
        }.subscribeBy(
            onNext = {
                println("On Next")
            },
            onError = {
               println("Error thrown")       
            },
            onComplete = {
                println("Complete")
            }
        ).addTo(subscriptions)

    }

```