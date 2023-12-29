<div align="center">

<img width="790" alt="Screenshot 2023-12-29 at 5 54 26 PM" src="https://github.com/devrath/RxKotlinWiki/assets/1456191/d0aa28b1-9248-4e9c-b97c-ab80c1cbd31d">

</div>

## `What is the FlatMap operator ?`
* A FlatMap operator helps us to transform the input of an observable to another observable, Then flattens it and sends as a result downstream.
* Imagine there are 6 emissions in the observable we are observing, Now when we apply a `FlatMap` operation we can transform each emission into 6 observables, Perform some operation on the observable, and then return as observable finally the results will be flattened into a list of final emissions to downstream


## `Code`
```kotlin
    private val flatMapObservable = Observable.just("USA","RUSSIA","AUSTRALIA")

    fun demoFlatMap() {

        flatMapObservable
            .flatMap{ input ->
                /**
                 * 1) Here we shall receive the string one by one
                 * 2) Pass it into a new observable
                 * 3) Get the result from the observable
                 */
                // <----------- Observable ----------->
                performFlatMapLongOperation(input)
            }
            .subscribe{
                // Finally the result of all the observables are flattened into a string on new emission
                println("Received-> $it")
            }

    }

    private fun performFlatMapLongOperation(input : String) : Observable<String> {

        return Observable.create {

            // Perform some operation (Let us assume long running operation)
            it.onNext("$input - observable")

            // Complete the current observable
            it.onComplete()
        }

    }
```

## `Output`
```kotlin
Received-> USA - observable
Received-> RUSSIA - observable
Received-> AUSTRALIA - observable
```