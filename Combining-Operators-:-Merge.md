<div align="center">

![download (1)](https://github.com/devrath/RxKotlinWiki/assets/1456191/8ad6d602-b1b7-4682-8727-6e99b5b84ff6)

</div>

## `What is the Merge operator ?`
* Here the emissions are asynchronous, meaning emissions are emitted as soon as one of the emissions are available.


## `Code`
```kotlin
    private val observableMerge1 = Observable.interval(1, TimeUnit.SECONDS).take(3)
    private val observableMerge2 = Observable.interval(2, TimeUnit.SECONDS).take(3)

    // Merging the two Observables
    private val mergedObservable = Observable.merge(observableMerge1, observableMerge2)

    fun merge() {
        // Subscribing to the merged Observable
        mergedObservable.subscribeBy(
            onNext = { value -> println("Received: $value") },
            onError = { error -> println("Error: $error") },
            onComplete = { println("Merging completed") }
        )
    }
```

## `Output`
```kotlin
Received: 0
Received: 0
Received: 1
Received: 2
Received: 1
Received: 2
Merging completed
```