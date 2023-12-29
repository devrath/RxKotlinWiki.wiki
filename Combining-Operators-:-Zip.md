<div align="center">

![1_oY4pB5RbNeloyauM1tpWmg](https://github.com/devrath/RxKotlinWiki/assets/1456191/499f825f-40bf-408b-a194-9fbeb60df4d7)

</div>

## `What is the Zip operator ?`
* The zip operator in RxKotlin is used to combine the emissions of multiple Observables in a pairwise manner. 
* It takes items emitted by each Observable and combines them into a single item using a provided function, then emits the result.

## `Code`
```kotlin
    private val observableZip1 = Observable.just(1, 2, 3)
    private val observableZip2 = Observable.just("Red", "Green", "Blue")

    // Combining the two Observables using the zip operator
    private val zippedObservable = Observable.zip(
        observableZip1,
        observableZip2
    ) { number, color -> "Number: $number, Color: $color" }

    fun zip() {
        // Subscribing to the zipped Observable
        zippedObservable.subscribeBy(
            onNext = { result -> println("Received: $result") },
            onError = { error -> println("Error: $error") },
            onComplete = { println("Zip completed") }
        )
    }
```

## `Output`
```kotlin
Received: Number: 1, Color: Red
Received: Number: 2, Color: Green
Received: Number: 3, Color: Blue
Zip completed
```