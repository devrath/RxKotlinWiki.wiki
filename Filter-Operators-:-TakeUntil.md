<div align="center">

<img width="630" alt="Screenshot 2023-12-29 at 11 55 43 AM" src="https://github.com/devrath/RxKotlinWiki/assets/1456191/71563cc3-4dff-425f-a121-7a8b11196c69">

</div>

## `What is the DistinctUntilChanged operator ?`
* TakeUntil will continue to take `onNext` event until we indicate a trigger to stop that event.


## `Code`
```kotlin
    // Create the observable
    private val takeUntilSubject = PublishSubject.create<String>()
    private val trigger = PublishSubject.create<Unit>()

    private fun subscribetakeUntilDemo() {
        takeUntilSubject.takeUntil(trigger).subscribeBy(
            onNext = { println("Element printed:-> $it") },
            onError = { println("Error Triggered") },
            onComplete = { println("Complete Triggered") }
        ).addTo(subscription)
    }
    fun takeUntilDemo() {
        // Subscribe the observer to the observable
        subscribetakeUntilDemo()
        // Publish some elements
        takeUntilSubject.onNext(episodeI)
        takeUntilSubject.onNext(episodeI)
        takeUntilSubject.onNext(episodeI)

        // Pass the onNext Event to trigger
        trigger.onNext(Unit)

        takeUntilSubject.onNext(episodeII)
        takeUntilSubject.onNext(episodeII)
        takeUntilSubject.onNext(episodeIII)

        // Indicate completion of stream
        takeUntilSubject.onComplete()
    }
```

## `Output`
```kotlin
Element printed:-> The Phantom Menace
Element printed:-> The Phantom Menace
Element printed:-> The Phantom Menace
Complete Triggered
```