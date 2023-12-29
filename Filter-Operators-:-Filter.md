<div align="center">

![1_Uaiw2DzhmlDwXOpYXUfmyg](https://github.com/devrath/RxKotlinWiki/assets/1456191/053de961-466b-4ef5-9c4d-8b5c717a0afe)

</div>

## `What is the filter operator ?`
* This operator helps you to receive only the `onNext` emission of an element that satisfies the predicate condition that we specify. 
* It ignores all the other `onNext` elements.
* It also allows `onError` and `onComplete` emissions.


## `Code`
```kotlin
    // Create the observable
    private val filterSubject = PublishSubject.create<String>()

    // Create the subscriber
    private fun subscribeFilterAt(){
        filterSubject.filter { it==episodeII }.subscribeBy(
            onNext = { println("Element printed:-> $it") },
            onError = { println("Error Triggered") },
            onComplete = { println("Complete Triggered") }
        )
    }

    fun filterDemo() {
        // Subscribe the observer to the observable
        subscribeFilterAt()
        // Publish some elements
        filterSubject.onNext(episodeI)
        filterSubject.onNext(episodeII)
        filterSubject.onNext(episodeIII)
        // Indicate completion of stream
        filterSubject.onComplete()
    }
```

## `Output`
```kotlin
Attack of the Clones
Complete Triggered
```