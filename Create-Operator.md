### `Observation`
* Note that here we are building the flow in a custom 
* Meaning we can control the `emissions` such as `onNext`, `onError`, `onComplete`
* The developer completely controls the emissions, subscription, error handling, and completing an observable.
----
* **`Code`**
```kotlin
class CreateObservableDemoVm @Inject constructor( ) : ViewModel() {

    private val subscriptions = CompositeDisposable()
    
    private val observable = Observable.create<String> { emit ->
        emit.onNext(episodeI)
        emit.onNext(episodeII)
        emit.onNext(episodeIII)
        emit.onComplete()
    }

    fun initiateDemo() {

        observable.subscribeBy (
            onNext = {
                println("Result-> $it")
            },
            onError = {
                println("ErrorMessage-> ${it.localizedMessage}")
            },
            onComplete = {
                println("Emissions are complete")
            }
        ).addTo(subscriptions)

    }
    
    fun cancel(){
        if(!subscriptions.isDisposed){
            subscriptions.dispose()
        }
    }

}
```
* **`Output`**
```kotlin
Result-> The Phantom Menace
Result-> Attack of the Clones
Result-> Revenge of the Sith
Emissions are complete
```