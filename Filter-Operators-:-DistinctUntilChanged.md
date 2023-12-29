<div align="center">

![distinctUntilChanged](https://github.com/devrath/RxKotlinWiki/assets/1456191/b2b3fd69-501b-4d17-95a3-4d6fefa0386b)

</div>

## `What is the DistinctUntilChanged operator ?`
* This operator filters out the elements that are same as the previous emission


## `Code`
```kotlin
    private val distinctUntilChangedSubject = PublishSubject.create<String>()

    // Create the subscriber
    private fun subscribeDistinctUntilChanged(){
        distinctUntilChangedSubject.distinctUntilChanged().subscribeBy(
            onNext = { println("Element printed:-> $it") },
            onError = { println("Error Triggered") },
            onComplete = { println("Complete Triggered") }
        ).addTo(subscription)
    }

    fun distinctUntilChangedDemo() {
        // Subscribe the observer to the observable
        subscribeDistinctUntilChanged()
        // Publish some elements
        distinctUntilChangedSubject.onNext(episodeI)
        distinctUntilChangedSubject.onNext(episodeI)
        distinctUntilChangedSubject.onNext(episodeI)
        distinctUntilChangedSubject.onNext(episodeII)
        distinctUntilChangedSubject.onNext(episodeII)
        distinctUntilChangedSubject.onNext(episodeIII)
        distinctUntilChangedSubject.onNext(episodeIII)
        distinctUntilChangedSubject.onNext(episodeIII)
        // Indicate completion of stream
        distinctUntilChangedSubject.onComplete()

    }
```

## `Output`
```kotlin
Element printed:-> The Phantom Menace
Element printed:-> Attack of the Clones
Element printed:-> Revenge of the Sith
Complete Triggered
```